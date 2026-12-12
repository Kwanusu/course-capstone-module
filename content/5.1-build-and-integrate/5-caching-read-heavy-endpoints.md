---
title: Caching a Read-Heavy Endpoint
---

# Caching a Read-Heavy Endpoint

Your product has at least one endpoint that is **read often and changes rarely**: a dashboard, a summary, a public listing. Computing it from scratch for every request wastes database time. This lesson caches one such endpoint in Redis and, more importantly, keeps it correct when the data changes.

You covered the cache API in the Django course (*Caching Strategies in Django*), using local memory, with Redis deferred to the cloud track. Here you use **Redis**, and you work with the part that lesson called the hard problem: **invalidation**. This lesson is deliberately narrow. You cache **one** endpoint, well.

Your running example is the agent dashboard, which shows the number of tickets in each status. Translate it to your own read-heavy endpoint.

## 1. Why Redis, not local memory?

Local-memory cache lives inside each Django process. In production you will run several processes (and later, possibly several containers). Each has its **own copy**, so one process can serve a number that another has already invalidated.

| | Local memory | Redis |
|---|---|---|
| Shared between processes | No | Yes |
| Survives a restart | No | Yes (while Redis runs) |
| Extra service | No | Yes (you already run it for Celery) |

Since you already have Redis for Celery, using it for the cache costs you nothing new. Use a **separate database number** (`/1`, where Celery uses `/0`) so that clearing one doesn't wipe the other.

## 2. Configure it

Django 4.0 and newer include a Redis backend. No extra package is needed beyond `redis`, which you installed for Celery.

```python
# settings.py
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": os.environ.get("CACHE_URL", "redis://localhost:6379/1"),
        "TIMEOUT": 300,
    }
}
```

Check it works in a Django shell:

```python
>>> from django.core.cache import cache
>>> cache.set("hello", "world", 30)
>>> cache.get("hello")
'world'
```

## 3. Measure first

Only cache what you have measured. Time the endpoint now, so you have a "before":

```bash
curl -s -o /dev/null -w "%{time_total}s\n" \
  -H "Authorization: Token <agent-token>" http://localhost:8000/api/dashboard/stats/
```

With a small dev database it will already be fast. To see a real difference, seed a few thousand rows (a management command or a quick script), or use `django-debug-toolbar` to watch the query count. Your README needs before-and-after numbers, and they only mean something if the "before" is slow enough to matter.

## 4. Cache the computation, after the permission check

```python
# dashboard/services.py
from django.core.cache import cache
from django.db.models import Count
from tickets.models import Ticket

STATS_KEY = "dashboard:stats:v1"
STATS_TTL = 300  # seconds


def compute_status_counts():
    counts = {status: 0 for status in Ticket.Status.values}     # include zeros
    rows = Ticket.objects.values("status").annotate(n=Count("id"))
    counts.update({row["status"]: row["n"] for row in rows})
    return counts


def get_status_counts():
    return cache.get_or_set(STATS_KEY, compute_status_counts, STATS_TTL)
```

```python
# dashboard/views.py
from rest_framework.response import Response
from rest_framework.views import APIView
from accounts.permissions import IsStaffRole
from .services import get_status_counts


class StatsView(APIView):
    permission_classes = [IsStaffRole]        # checked BEFORE the cache is touched

    def get(self, request):
        return Response(get_status_counts())
```

Note the order. Permission classes run first, so a customer is refused before the cache is ever read. The cache is never a way around authorisation.

### Why not `@cache_page`?

`cache_page` caches the **whole HTTP response, keyed by URL**. For an endpoint that varies by user it's dangerous: unless you configure `Vary: Authorization`, one user's response can be served to another. Caching the **data** (as above) after the permission check is safer and easier to invalidate. Prefer the low-level API for authenticated endpoints.

## 5. Scope the key to what the data depends on

Ask: *does this result differ between users?*

| Data | Key |
|---|---|
| Same for every agent (all ticket counts) | `dashboard:stats:v1` |
| Differs by user ("my open tickets") | `dashboard:stats:v1:user:{user.id}` |
| Differs by role | `dashboard:stats:v1:role:{role}` |

If you get this wrong, one user is served another's data, and that is a security bug and not just a stale number. The wider the key's scope, the better the hit rate. The narrower, the safer. Choose deliberately and note the decision.

The `v1` in the key is a **version**. If you change the shape of the cached value in a later deploy, bump it to `v2` so the new code never reads old-shaped data.

## 6. Invalidation: keep it correct

Caching has two honest strategies, and the best systems use both:

1. **Invalidate on change.** When a ticket is created, updated or deleted, delete the cached value.
2. **Expire anyway.** The TTL is a safety net, so even a missed invalidation heals itself within five minutes.

```python
# tickets/signals.py
from django.core.cache import cache
from django.db import transaction
from django.db.models.signals import post_delete, post_save
from django.dispatch import receiver
from dashboard.services import STATS_KEY
from .models import Ticket


@receiver([post_save, post_delete], sender=Ticket)
def invalidate_stats(sender, **kwargs):
    transaction.on_commit(lambda: cache.delete(STATS_KEY))
```

```python
# tickets/apps.py
from django.apps import AppConfig

class TicketsConfig(AppConfig):
    name = "tickets"

    def ready(self):
        from . import signals  # noqa: F401  (registers the receivers)
```

Two details matter:

- **`on_commit` again.** If you delete the key *before* the transaction commits, another request can recompute and re-cache the *old* numbers in the gap. Deleting after the commit closes it.
- **Register the receivers in `ready()`.** If `signals.py` is never imported, nothing fires, and nothing tells you.

### What signals don't catch

Signals fire per model instance. These **bypass them**, and leave stale data:

```python
Ticket.objects.filter(status="open").update(status="closed")   # no post_save!
Ticket.objects.bulk_create([...])                              # no post_save
Ticket.objects.bulk_update(objs, ["status"])                   # no post_save
```

If you use bulk operations on cached data, invalidate by hand next to them, or avoid bulk updates on those models. Your TTL will eventually heal the miss, but you should know the gap exists.

### Failing safe if Redis is down

If Redis is unreachable, `cache.get` raises and your dashboard returns a 500. A cache should only ever make things faster, so it must never make them *fail*:

```python
# dashboard/services.py
import logging
from redis.exceptions import RedisError

logger = logging.getLogger(__name__)


def get_status_counts():
    try:
        cached = cache.get(STATS_KEY)
    except RedisError:
        logger.warning("Cache unavailable, computing directly", exc_info=True)
        return compute_status_counts()
    if cached is not None:
        return cached

    counts = compute_status_counts()
    try:
        cache.set(STATS_KEY, counts, STATS_TTL)
    except RedisError:
        logger.warning("Could not write to cache", exc_info=True)
    return counts
```

This replaces the `get_or_set` version, which is shorter but not safe. The same applies to `invalidate_stats`: if `cache.delete` raises, log and move on, and the TTL will heal it. (Your health endpoint is what *reports* that Redis is down, and the cache doesn't need to.)

## 7. Prove it works

You need evidence, for the README and for the milestone check.

**Hits and misses.** Redis counts them:

```bash
docker compose exec redis redis-cli -n 1 INFO stats | grep keyspace
# keyspace_hits:42
# keyspace_misses:3
```

Call the endpoint several times and watch `keyspace_hits` rise. (These counters are for the whole Redis instance. Note the numbers before and after, rather than reading the absolute value.)

**Timing.** Use the same `curl` as in section 3, once cold and a few times warm.

**Invalidation.** Show the sequence: read the counts, create a ticket, read again, and the number changes **immediately**, not five minutes later.

## 8. Test it

Use local memory in tests, so they need no Redis and stay fast:

```python
# dashboard/tests.py
from django.core.cache import cache
from django.test import override_settings
from rest_framework.test import APITestCase
from accounts.models import User
from tickets.models import Ticket

LOCMEM = {"default": {"BACKEND": "django.core.cache.backends.locmem.LocMemCache"}}


@override_settings(CACHES=LOCMEM)
class StatsCacheTests(APITestCase):
    def setUp(self):
        cache.clear()
        self.agent = User.objects.create_user("a", password="pw-12345-x", role="agent")
        self.customer = User.objects.create_user("c", password="pw-12345-x")
        self.url = "/api/dashboard/stats/"

    def test_second_request_uses_no_database_queries(self):
        self.client.force_authenticate(self.agent)
        self.client.get(self.url)                       # warms the cache
        with self.assertNumQueries(0):                  # ← proves it was served from cache
            self.client.get(self.url)

    def test_creating_a_ticket_invalidates_the_cache(self):
        self.client.force_authenticate(self.agent)
        before = self.client.get(self.url).data["open"]
        with self.captureOnCommitCallbacks(execute=True):
            Ticket.objects.create(title="New", description="x", customer=self.customer)
        after = self.client.get(self.url).data["open"]
        self.assertEqual(after, before + 1)

    def test_deleting_a_ticket_invalidates_the_cache(self):
        ticket = Ticket.objects.create(title="T", description="x", customer=self.customer)
        self.client.force_authenticate(self.agent)
        before = self.client.get(self.url).data["open"]
        with self.captureOnCommitCallbacks(execute=True):
            ticket.delete()
        self.assertEqual(self.client.get(self.url).data["open"], before - 1)

    def test_customer_cannot_read_stats(self):
        self.client.force_authenticate(self.customer)
        self.assertEqual(self.client.get(self.url).status_code, 403)
```

Notes:
- `assertNumQueries(0)` on the second call is the strongest cache test there is. It can't pass unless the data came from the cache. (If your authentication does a query per request, such as token lookup, use `force_authenticate` as above, which skips it, or count the expected queries instead of zero.)
- `captureOnCommitCallbacks(execute=True)` is needed for the same reason as in lesson 4.
- The last test is a reminder that the cache must **not** weaken your permission matrix.

## 9. When a cache is the wrong answer

Add a cache because you've measured a slow query, not because it feels like good practice. Caching adds a second copy of your data that can be wrong. If the endpoint is already fast, or if its data changes on almost every request, you'd be adding invalidation bugs for no gain. In week 3 you will be asked to measure one real bottleneck and justify one fix. This may well be it, or it may be something else, such as a missing `select_related` or an index.

## Gotchas

- **Caching a Django model or queryset.** Cache plain data (dicts, lists, numbers) and never a lazy queryset.
- **No TTL.** A cache entry with no expiry and a missed invalidation is wrong forever.
- **Keys that collide.** Use a clear prefix (`dashboard:stats:v1`). Redis is shared with whatever else you cache.
- **Caching per-user data under a shared key.** See section 5.
- **Forgetting that tests share a cache.** Call `cache.clear()` in `setUp`, or tests pass or fail depending on their order.
- **Testing with `@cache_page`.** If you did use it, it can make tests pass because of stale data. This is one more reason to cache data, not responses.

## Apply to your project

- [ ] One read-heavy endpoint chosen, and a before timing taken
- [ ] Redis cache configured on its own database number, from an environment variable
- [ ] Data cached **after** the permission check, with a clear key and a TTL
- [ ] The key scoped to what the data depends on, and the decision noted
- [ ] Invalidation on create, update and delete, through `on_commit`, and receivers registered in `ready()`
- [ ] A known list of what bypasses signals (bulk operations) in your project
- [ ] Redis-down handled so the endpoint still works
- [ ] Evidence: hit counts, before and after timings, and the invalidation sequence in your README
- [ ] Tests: served from cache (`assertNumQueries(0)`), invalidated on create and delete, permissions unchanged

## Key Takeaways

- **Redis is shared across processes.** Local memory is not. That's why production uses Redis.
- **Cache the data after the permission check,** not the response. The cache must never be a way around authorisation.
- **The key must match the data's audience.** Too wide a key leaks one user's data to another.
- **Invalidate on change, and keep a TTL as the safety net.** Use `on_commit` so you don't re-cache old values.
- **Signals miss bulk operations.** Know where yours are.
- **A cache should never cause an outage.** Fail open to the database.
- **Measure before and after.** No evidence, no cache.

Next, you'll put all of it together in the Milestone 1 challenge.
