---
title: Observability and Scaling Basics
---

# Observability and Scaling Basics

Your project is live and your deploys are automatic. Now a harder question: **how will you know when something is wrong, and what will you do about it?** Without answers, the first person to report an outage is your user.

This lesson covers two linked things:

1. **Observability:** being able to see what the system is doing, through logs, health checks and alerts.
2. **Scaling basics:** finding one real bottleneck, fixing it, and proving the fix. This produces **decision record #5**.

Keep it small. You are not building a monitoring platform. You are making a one-server system understandable.

## 1. Four questions

| Question | How you answer it |
|---|---|
| **Is it up?** | A health check, watched from **outside** |
| **What happened?** | Logs you can search, and follow one request through |
| **Is it slow or failing?** | Response times and error counts |
| **Is it about to run out of something?** | Memory, disk, and queue length |

## 2. Logs

### Where they go

Everything your containers print to the console is collected by Docker:

```bash
docker compose logs --tail=100 backend
docker compose logs -f worker
docker compose logs --since 10m web
```

Make sure each service **writes to the console** and not to a file inside the container. Gunicorn and Celery already do from the settings in earlier weeks.

### Stop the logs filling your disk

By default, Docker keeps every container's logs forever. On a small server, one noisy service can fill the disk, and a full disk takes the whole system down, database included. Cap them in the production file:

```yaml
# compose.prod.yaml: add at the top, and a `logging: *logging` line to each service
x-logging: &logging
  driver: json-file
  options:
    max-size: "10m"      # rotate at 10 MB
    max-file: "3"        # keep 3 files, so at most about 30 MB per service

services:
  db:
    logging: *logging
  redis:
    logging: *logging
  backend:
    # ... (what you already have)
    logging: *logging
  # ... and the same line on worker and web
```

(Existing containers need recreating for this to apply. The next deploy does that.)

### Levels mean something

| Level | Use for |
|---|---|
| `DEBUG` | Detail for development. Off in production |
| `INFO` | Normal events worth knowing: "reply created", "task queued" |
| `WARNING` | Something odd that the system handled: "cache unavailable, using the database" |
| `ERROR` | Something failed that shouldn't have |

If everything is `INFO`, nothing stands out. If you log an `ERROR` for something expected, you'll learn to ignore errors.

### Never log secrets or personal data

Don't log passwords, tokens, API keys, full request bodies, or personal details. Logs get copied, searched, shared in chats and kept for months. Log **IDs** (`ticket=42`) and not content. This one is a habit worth forming now.

### Follow one request across the system

A user says "it failed at 14:32". With several services and many requests, finding *their* request in the logs is slow unless every request carries an **ID**. NGINX can create one for free, and your code can pass it along.

**1. NGINX stamps each request**, returns the ID to the client, and passes it on (add these to both `local.conf` and `prod.conf`):

```nginx
# frontend/nginx/prod.conf: at the top of the file, before `upstream`
log_format traced '$remote_addr "$request" $status $body_bytes_sent rt=$request_time rid=$request_id';
access_log /dev/stdout traced;

# ... and inside the `server` block, next to the other proxy_set_header lines
proxy_set_header X-Request-ID $request_id;
add_header       X-Request-ID $request_id always;
```

Now every response carries an `X-Request-ID` header (`curl -I` shows it), and NGINX's own log has the same value.

**2. Gunicorn logs it.** Move its settings to a file that Gunicorn reads automatically from its working directory:

```python
# backend/gunicorn.conf.py
bind = "0.0.0.0:8000"
workers = 3
accesslog = "-"
errorlog = "-"
# the real client IP and request ID come from the headers NGINX sets. %(D)s is the time taken, in microseconds
access_log_format = '%({x-real-ip}i)s "%(r)s" %(s)s %(b)s %(D)sus rid=%({x-request-id}i)s'
```

Then the backend's command in `compose.yaml` shrinks to `gunicorn config.wsgi:application`, since `bind`, `workers` and the logs now come from the file.

**3. Your own log lines carry it too.** A small middleware reads the ID, and a logging filter adds it to every line:

```python
# core/request_id.py
import contextvars
import logging

request_id_var = contextvars.ContextVar("request_id", default="-")


class RequestIdFilter(logging.Filter):
    def filter(self, record):
        record.request_id = request_id_var.get()
        return True


class RequestIdMiddleware:
    """Reads the ID that NGINX stamped on the request and attaches it to every log line."""

    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        token = request_id_var.set(request.META.get("HTTP_X_REQUEST_ID", "-"))
        try:
            return self.get_response(request)
        finally:
            request_id_var.reset(token)
```

```python
# settings.py
MIDDLEWARE = [
    "core.request_id.RequestIdMiddleware",     # first, so everything after it is covered
    "django.middleware.security.SecurityMiddleware",
    # ... the rest
]

LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "filters": {"request_id": {"()": "core.request_id.RequestIdFilter"}},
    "formatters": {
        "plain": {"format": "%(asctime)s %(levelname)s %(name)s rid=%(request_id)s %(message)s"},
    },
    "handlers": {
        "console": {"class": "logging.StreamHandler", "filters": ["request_id"], "formatter": "plain"},
    },
    "root": {"handlers": ["console"], "level": os.environ.get("LOG_LEVEL", "INFO")},
}
```

Then log meaningful domain events, with IDs and no content:

```python
import logging
logger = logging.getLogger(__name__)

# in perform_create for a reply:
logger.info("reply created ticket=%s reply=%s by=%s", ticket.id, reply.id, request.user.id)
```

Now you can trace a failure end to end:

```bash
curl -si https://yourdomain/api/tickets/ -H "Authorization: Token ..." | grep -i x-request-id
# x-request-id: 9f1c...

docker compose logs --since 5m web backend | grep 9f1c
# the NGINX line and every backend line for that one request, side by side
```

Celery task logs won't have a request ID (they run later, outside the request). Log the **task's own ID or the object ID** (`reply=7`) so you can connect them by hand.

## 3. Health checks, watched from outside

The health endpoint from week 1 tells you whether the app is OK, but only if something **asks**. And if the whole server is down, nothing on it can tell you. You need a check that runs **elsewhere**.

Use an external uptime monitor. Several have free plans (search for "uptime monitoring", and check each one's current limits). Set it up to:

- Request `https://yourdomain/api/health/` every 1 to 5 minutes
- Treat anything other than **200** as down (your endpoint returns 503 when the database or Redis is unavailable)
- **Notify you** by email or chat

**Show that it works.** An alert you've never seen fire is an assumption:

```bash
docker compose stop redis        # on the server
# wait for the monitor's next check, and confirm that you got the alert
docker compose start redis       # and the recovery message
```

That output is milestone evidence: "I deliberately broke Redis, and the monitor told me within N minutes."

### Watch your backups too

A nightly cron job that quietly stops running is a classic failure. Many monitors offer a **"heartbeat" check**: your job pings a URL when it succeeds, and you're alerted if the ping **doesn't arrive**. Add one line to the end of `scripts/backup.sh`:

```sh
curl -fsS --retry 3 "$BACKUP_HEARTBEAT_URL" > /dev/null || true
```

(Set `BACKUP_HEARTBEAT_URL` in the server's `.env`. The `|| true` stops a monitoring problem from failing the backup itself.)

## 4. Things that run out

On one server, the usual things to run out of are **memory**, **disk** and **a queue that never drains**:

```bash
free -h                              # memory and swap
df -h /                              # disk space
docker stats --no-stream             # memory and CPU per container
docker system df                     # what Docker is using on disk
docker compose exec redis redis-cli llen celery     # tasks waiting for a worker
```

If `llen celery` keeps growing, your worker can't keep up (or isn't running). If `df` is above about 80%, find out why before it hits 100%. Old images are a common cause (`docker image prune`, which removes only unused images, is safe to run).

Check these when you set up monitoring, and note in your README what "normal" looks like, so that you can tell when it changes.

### Errors you didn't see coming

An unhandled exception is logged at `ERROR` with a traceback, so it's in your logs. For a project of this size that is enough. Tools such as Sentry group and alert on exceptions automatically, which is worth mentioning in your defence as the next step, but isn't required.

## 5. Scaling basics: find one bottleneck, fix it, prove it

"Will it scale?" is too vague to answer. The useful version is: **what is the first thing that would break, and how do I know?** You answer it by measuring, never by guessing.

The method:

1. **Measure** how the system behaves under load, and write the numbers down.
2. **Find** the slowest or scarcest part.
3. **Change one thing.**
4. **Measure again** under identical conditions.
5. **Write it up** as decision record #5.

### Step 1: put load on it

Use a small load test against **your own** system. Don't point load tools at anything you don't own. Start small, because 10 simulated users for 30 seconds is plenty to see a problem on a small server, and run it at a quiet time.

```js
// loadtest/tickets.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 10,                 // 10 simulated users at once
  duration: '30s',
  thresholds: {
    http_req_failed: ['rate<0.01'],       // under 1% errors
    http_req_duration: ['p(95)<500'],     // 95% of requests under 500 ms
  },
};

export function setup() {
  const res = http.post(
    `${__ENV.BASE_URL}/api/auth/login/`,
    JSON.stringify({ username: __ENV.LT_USER, password: __ENV.LT_PASS }),
    { headers: { 'Content-Type': 'application/json' } },
  );
  return { token: res.json('token') };
}

export default function (data) {
  const res = http.get(`${__ENV.BASE_URL}/api/tickets/`, {
    headers: { Authorization: `Token ${data.token}` },
  });
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

```bash
docker run --rm -i -e BASE_URL=https://yourdomain -e LT_USER=loadtest -e LT_PASS='...' \
  grafana/k6 run - < loadtest/tickets.js
```

(Create a dedicated test user for this, and don't put its password in git.) Pick the endpoint that matters most for **your** project, which is usually your main list view or your cached endpoint. For a fair test, give your database enough rows that queries have real work to do (a few thousand, from a seed script).

Read the summary for three numbers:

| Number | Meaning |
|---|---|
| `http_req_duration` **p(95)** | 95% of requests were faster than this. It's the number users feel |
| `http_req_failed` | The share of requests that errored |
| `http_reqs` | Requests per second the server handled |

While it runs, watch the server in a second terminal: `docker stats`. Is the backend's CPU at 100%? Is memory climbing? Is the database busy?

### Step 2: find the cause

Where the time goes decides the fix:

| What you see | Likely cause | Look with |
|---|---|---|
| Slow even for one user; database busy | Too many queries (**N+1**) or a missing index | Query counts, `EXPLAIN ANALYZE` |
| Fast alone, slow under load; backend CPU high | Not enough Gunicorn workers, or heavy work in the request | `docker stats`, request times in the log |
| Slow only on one endpoint | That endpoint does too much | Per-request time (`%(D)s`) in the Gunicorn log |
| Errors under load, "too many connections" | Database connection limit | Postgres logs |
| Fine, but tasks pile up | The worker can't keep up | `llen celery` |

Two tools that find most problems on a project like this:

**Count the queries.** A list that makes one query per row is the classic. Measure it in a test and keep the number constant:

```python
def test_ticket_list_uses_a_constant_number_of_queries(self):
    for i in range(20):
        Ticket.objects.create(title=f"T{i}", description="x", customer=self.customer)
    self.client.force_authenticate(self.agent)
    # Run once to see the count, then pin it. It must NOT grow with the number of tickets.
    with self.assertNumQueries(3):
        self.client.get("/api/tickets/")
```

If the count rises with the data, add `select_related` / `prefetch_related` (week 1, lesson 2).

**Ask Postgres how it runs a query:**

```bash
docker compose exec db psql -U app -d app -c \
  "EXPLAIN ANALYZE SELECT * FROM tickets_ticket WHERE status = 'open' ORDER BY created_at DESC LIMIT 20;"
```

A `Seq Scan` over a large table is a sign that you may need an index. An `Index Scan` is good. (On a tiny table Postgres picks a sequential scan on purpose, so this only means something with realistic amounts of data.)

```python
class Meta:
    indexes = [models.Index(fields=["status", "-created_at"])]
```

### Step 3: change one thing

Pick the single change with the best payoff, and **only one**, or you won't know which helped. The usual menu, roughly in order of cost:

1. **Fix N+1 queries** (`select_related`, `prefetch_related`)
2. **Add an index** for a filter or sort you use constantly
3. **Cache** a read-heavy result (week 1, lesson 5)
4. **Paginate** or limit what an endpoint returns
5. **Tune Gunicorn workers**, if CPU is the limit and memory allows
6. **Move work out of the request** into Celery
7. **Increase the server size**, the simplest fix and sometimes the right one

Notice the order. A bigger server is the *last* thing to try, because it costs money every month and hides the cause.

### Step 4: measure again

Run **exactly** the same test under the same conditions. Record before and after:

| | Before | After |
|---|---|---|
| p(95) latency | | |
| Requests per second | | |
| Error rate | | |
| Queries per request | | |

If it didn't improve, that's a result too. Write down what you learned and what you'd try next.

### A back-of-envelope check

Estimates tell you whether a result is believable. A Gunicorn worker handles one request at a time. With 3 workers and an average request of 80 ms:

```
capacity ≈ workers ÷ time per request = 3 ÷ 0.08 s ≈ 37 requests per second
```

If you expect 200 users, each making a request every 10 seconds, that is about 20 requests per second, which is under the ceiling. At 10 times as many users it isn't, and you'd have a measured reason to add workers or reduce time per request. Compare this estimate with what your load test showed. If they're far apart, something else is the limit.

## 6. What changes at 10 times the load?

You'll be asked this in the defence, so work out your own answer now. For a stack like yours, roughly in the order things break:

| First to strain | Why | Typical next step |
|---|---|---|
| **Gunicorn workers** | Each handles one request at a time | More workers (memory permitting), or faster requests |
| **Database queries** | The database is shared by everything | Indexes, fewer queries, caching |
| **Database connections** | Each worker holds one | A connection pooler such as PgBouncer |
| **The worker queue** | Tasks arrive faster than they're done | More worker concurrency, or another worker container |
| **The single server** | One machine, one failure | Bigger server first. Then separate the database. Then a second backend behind a load balancer |
| **Disk** | Logs, backups, images | Rotation, retention, pruning |

Look at what you already have in your favour: your files are in object storage, your cache and queue are in Redis, and your sessions or tokens live in the database. Your **backend is stateless**, so running a second copy is possible. That's the result of choices from weeks 1 and 2.

## 7. Decision record #5

Write it with the [template](../../brief/decision-record-template.md), as a scaling or caching decision for **your** project. It should hold:

- **The problem,** measured: what you ran, and the numbers
- **The cause** you found, and how you found it
- **The change** you made, and the alternatives you didn't (use the menu above)
- **The result:** the before and after table
- **The cost** of the change, in money, complexity and your time
- **A review trigger,** such as "p(95) above 500 ms for a week" or "more than 50 concurrent users"

## Gotchas

| Symptom | Likely cause |
|---|---|
| The logs show NGINX's IP for every client | `X-Real-IP` isn't read. Use the `x-real-ip` header in the access log format |
| `rid=-` everywhere in the app log | The middleware isn't first in `MIDDLEWARE`, or NGINX isn't setting `X-Request-ID` |
| Gunicorn ignores `gunicorn.conf.py` | It isn't in the working directory (`/app`), or the command passes conflicting flags |
| The disk filled up anyway | The log limits only apply to containers created after the change. Redeploy |
| The monitor says "up" while the site is broken | It checks `/` and not `/api/health/`, or it doesn't look at the status code |
| The load test is throttled or blocked | Rate limiting (week 1), or the hosting provider. Keep the test small and use a logged-in test user |
| Results vary a lot between runs | Something else is using the server, or the cache is warm in one run and cold in the other. Control for both |
| "It got faster" but you can't show it | No before measurement. Always measure first |

## Apply to your project

- [ ] Log rotation set for every service in `compose.prod.yaml`
- [ ] Request IDs from NGINX through to your log lines. You can trace one request with `grep`
- [ ] Domain events logged with IDs, no secrets or content
- [ ] An external monitor on `/api/health/`, and a **demonstration** that it alerts when you stop Redis
- [ ] A heartbeat or another way of noticing that backups stopped
- [ ] You know what normal looks like for memory, disk and queue length
- [ ] One bottleneck **measured** (numbers), **one change** made, **measured again**
- [ ] Decision record #5 written, with the before and after
- [ ] Your own answer to "what breaks first at 10 times the load?"

## Key Takeaways

- **Ask four questions:** up? what happened? slow or failing? running out?
- **Rotate logs,** or they fill your disk. Never log secrets.
- **A request ID** lets you follow one request across NGINX, Gunicorn and Django.
- **Watch from outside.** A system can't report its own total failure.
- **Prove your alert works** by breaking something on purpose.
- **Measure, change one thing, measure again.** A bigger server is the last fix, not the first.
- **A stateless backend is what makes growing possible.** Your earlier choices already helped.

Next, you'll turn everything you've built and decided into a defence of your architecture.
