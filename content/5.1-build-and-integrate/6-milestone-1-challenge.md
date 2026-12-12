---
title: "Milestone 1 Challenge: The Whole Product, Locally"
---

# Milestone 1 Challenge: The Whole Product, Locally

## Objective

Have your own project working end to end on your machine: a Django API with enforced roles, a React app that uses it, a background task, a cached endpoint and a test suite that proves the rules hold.

This is the milestone, not a new lesson. Everything you need is in lessons 1 to 5, apart from one small piece (the health endpoint, below). Most of your week goes here.

You are checked against **your own approved proposal** and the eight required capabilities. The full scoring is in the [Milestone 1 rubric](../../rubrics/milestone-1-build.md). Read it before you start, and again before you submit, because it is the exact list the instructor will use.

## Before you start

- [ ] Your proposal is approved (lesson 1)
- [ ] `docker compose up -d` starts Postgres and Redis
- [ ] You can run `runserver`, the Celery worker and `npm run dev` together
- [ ] Your permission matrix and endpoint list are written down

## What to build

Work through these in any order that suits your project. They match the rubric's criteria.

### 1. Authentication
Register, login, logout and `/api/auth/me/`. Unauthenticated calls to protected endpoints are refused. Note the approach you chose and why, since it becomes decision record #1 later. *(Lessons 2 and 3)*

### 2. Roles and permissions
At least two roles with different access, and ownership rules (users can't read or change each other's records). Enforced **in the API**, and checked by calling the API directly, not by clicking in the UI. *(Lesson 2)*

### 3. Domain model and workflow
At least three related models, full CRUD through DRF, and one workflow with states or steps. Only the right roles can move it, and invalid moves are rejected. *(Lesson 2)*

### 4. File handling
Files are uploaded through the API, validated for type and size, and stored through a storage setting you can switch by configuration. Local storage works now, and S3 or R2 comes in week 2. *(Lesson 2, section 8)*

### 5. Asynchronous work
One Celery task, triggered by something in your domain, with Redis as the broker. The request returns without waiting for it, and a broker outage doesn't fail the request. *(Lesson 4)*

### 6. Caching
One read-heavy endpoint cached in Redis, and invalidated when the data changes. *(Lesson 5)*

### 7. The React app
Login, a list with filters, a detail view, a create or edit form, and at least one view for a non-default role. Routes are protected by role, and every data view has loading, error and empty states. *(Lesson 3)*

### 8. The health endpoint

This is the one piece not covered in a lesson. Monitoring tools and your week 3 deploy pipeline will call `/api/health/` to ask "is the app working?", so it has to tell the truth. An endpoint that always returns 200 is worse than none, because it hides outages.

```python
# core/views.py
import logging
from django.core.cache import cache
from django.db import connection
from rest_framework.permissions import AllowAny
from rest_framework.response import Response
from rest_framework.views import APIView

logger = logging.getLogger(__name__)


class HealthView(APIView):
    permission_classes = [AllowAny]
    authentication_classes = []     # no login needed to check health
    throttle_classes = []           # monitors poll often. Don't rate limit them

    def get(self, request):
        checks = {}

        try:
            connection.ensure_connection()
            checks["database"] = "ok"
        except Exception:
            logger.exception("Health check: database unavailable")
            checks["database"] = "down"

        try:
            cache.set("health:ping", "1", 10)       # a real round trip to Redis
            checks["redis"] = "ok"
        except Exception:
            logger.exception("Health check: redis unavailable")
            checks["redis"] = "down"

        healthy = all(v == "ok" for v in checks.values())
        return Response(
            {"status": "ok" if healthy else "unhealthy", "checks": checks},
            status=200 if healthy else 503,
        )
```

```python
# config/urls.py
path("api/health/", HealthView.as_view()),
```

Points worth noticing:

- **It returns 503 when something is down.** Tools treat any non-200 as a failure, and that is how your pipeline will know to roll back in week 3.
- **It does a real round trip.** `ensure_connection()` and `cache.set` actually talk to the services. Checking that a setting exists proves nothing.
- **It opts out of throttling.** Your lesson 2 settings rate-limit anonymous users. Without `throttle_classes = []`, a monitor polling every 10 seconds would get blocked.
- **It exposes nothing sensitive.** It says "ok" or "down", and never connection strings or error messages. Details go in the logs.
- **Add the broker if your project depends on it heavily.** You may also ping the Celery broker. Decide, and write down why or why not.

Test it, including the failure case:

```python
# core/tests.py
from unittest import mock
from django.test import TestCase, override_settings

LOCMEM = {"default": {"BACKEND": "django.core.cache.backends.locmem.LocMemCache"}}


@override_settings(CACHES=LOCMEM)      # tests shouldn't need a running Redis
class HealthTests(TestCase):
    def test_healthy(self):
        response = self.client.get("/api/health/")
        self.assertEqual(response.status_code, 200)

    def test_returns_503_when_database_is_down(self):
        with mock.patch("django.db.backends.base.base.BaseDatabaseWrapper.ensure_connection",
                        side_effect=Exception("db down")):
            response = self.client.get("/api/health/")
        self.assertEqual(response.status_code, 503)
        self.assertEqual(response.json()["checks"]["database"], "down")
```

These tests swap in an in-memory cache so they don't depend on Redis. The real "Redis is down" check is the manual one below, because only a real stopped service proves your endpoint notices.

For the milestone check you will also **stop the real service** and show it:

```bash
docker compose stop redis
curl -i http://localhost:8000/api/health/      # expect 503
docker compose start redis
curl -i http://localhost:8000/api/health/      # expect 200
```

## Tests

Your tests must cover three things, with coverage reported:

1. **Models:** your workflow rules (legal and illegal transitions) and any model methods.
2. **Permissions:** every role against every endpoint, **including the denied cases**, with at least two users of the lowest role so that the "someone else's record" case is tested. *(The lesson 2 matrix)*
3. **The Celery task:** the task itself, that it is idempotent, and that the API triggers it. *(Lesson 4)*

Add tests for your cache (served from cache, invalidated on change) and your health endpoint as well.

```bash
cd backend
coverage run manage.py test
coverage report
```

Coverage is a measuring tool and not a goal in itself. A high number with no permission denials tested is worse than a lower number that covers the denials. Look at what the report says is *uncovered*, and ask whether any of it is a rule you'd be embarrassed to find broken.

## Collect your evidence

The rubric says evidence beats claims, so gather it as you go and put it in your README. Don't try to rebuild it all on submission day.

| Capability | Evidence to keep |
|---|---|
| Roles | The permission test matrix, passing |
| Async | The `curl` timing showing a fast response, and the worker log showing the delayed work |
| Caching | Before and after timings, `keyspace_hits` rising, and the "change then read again" sequence |
| Health | Stopping Redis and showing the 503, then recovering |
| Tests | The `coverage report` output |
| Secrets | A clean check of your repository (see below) |

### Check your repository for secrets

```bash
git status                       # .env must not be listed
git check-ignore -v .env         # should show the .gitignore rule
git log --all -p -S "SECRET_KEY=" -- . ':!*.example'     # should show nothing real
```

If a real secret was ever committed, deleting it in a later commit isn't enough, because it stays in history. Treat that secret as **compromised and replace it**, and then remove it from history or start the repository fresh while it's still small.

## Submission

Submit your repository to your instructor. It must include:

- **`README.md`** with: what the product does and for whom (link your approved proposal), local setup steps that work as written, how to run the tests, and your evidence from the table above.
- **`.env.example`** with every variable and no real values.
- **`compose.yaml`** that starts Postgres and Redis.
- **Your ERD, permission matrix and endpoint list** (lesson 1), updated to match what you actually built. If you deviated from the proposal, say what changed and why.
- **Tests** that pass in a clean environment.

### Do a fresh-clone test

The instructor will check from a fresh clone. So should you, before submitting:

```bash
cd /tmp                                    # anywhere outside your project
git clone <your-repo-url> fresh-check
cd fresh-check
cp .env.example .env                       # then fill in the values
docker compose up -d
cd backend && python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py test
```

If any step needs knowledge that isn't in your README, the README is incomplete. Fix it. Most "it works on my machine" failures show up here, for example a package you installed but never added to `requirements.txt`, or a variable missing from `.env.example`.

## Self-check against the rubric

Before you submit, go through the [rubric](../../rubrics/milestone-1-build.md) yourself. Every row marked ★ must be **Meets** to pass. A quick version:

- [ ] Built what you proposed, or the README explains the changes
- [ ] Register and login work, and protected endpoints return 401 without a token
- [ ] At least two roles, and each denial is verified by calling the API directly
- [ ] Three or more related models with a workflow, and illegal transitions are rejected
- [ ] Uploads are validated, and the storage backend is chosen by configuration
- [ ] The task is triggered by your domain, and the request doesn't wait for it
- [ ] A cached endpoint that is invalidated on change, with evidence
- [ ] React: login, filtered list, detail, form, a role-specific view, all with loading, error and empty states
- [ ] `/api/health/` returns 503 when the database or Redis is down
- [ ] Tests pass and cover models, every role against every endpoint, and the task. Coverage is reported
- [ ] No secrets in git. `.env.example` exists. All configuration comes from the environment

## Common reasons for a "not yet"

These are the problems instructors most often find. Check for them yourself first.

| What goes wrong | Where to look |
|---|---|
| A customer can read or edit someone else's record | Lesson 2, sections 5 and 9. Is the queryset scoped? Do you test with two customers? |
| A user can send `role` and promote themselves | Lesson 2, section 3 |
| The "async" task actually runs inside the request | Lesson 4, section 5. Do the `sleep` check |
| The task fires before the data is saved, intermittently | Lesson 4, section 4. Use `on_commit` |
| The cache serves stale data after an edit | Lesson 5, section 6. Check your bulk operations |
| Health endpoint always returns 200 | This lesson. Stop the service and look |
| Permission rules exist only in React | Lesson 3, section 9. Call the API directly |
| README setup steps don't work | The fresh-clone test above |
| Settings read a secret with a hard-coded fallback | Lesson 1, section 7 |

## If you're behind

Look at your cut list from lesson 1. The required capabilities can't be cut, so cut **features inside your domain**. A small, complete product that meets all eight capabilities passes, and a larger one with a missing capability doesn't. If you're stuck on a technique, ask early, since the shared techniques (Celery, caching, permissions) are the same across everyone's projects, and a quick question is cheaper than a lost day.

Good luck!
