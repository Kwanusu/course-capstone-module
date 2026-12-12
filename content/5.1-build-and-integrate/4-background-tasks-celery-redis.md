---
title: Background Tasks with Celery and Redis
---

# Background Tasks with Celery and Redis

Some work is too slow, or too unreliable, to do while a user waits: sending email, processing an image, generating a report, importing a file, calling an outside API. This lesson moves that work out of the request using **Celery**, with **Redis** as the broker.

The Django course introduced Celery in its cloud track (*Celery for Background Tasks*). That lesson covers the concepts and the basic setup. This one applies it to a real product, and focuses on what goes wrong: sending before the data is saved, duplicate emails, a broker that's down, and testing.

Your project needs **at least one task triggered by something that happens in your domain**. Email is the usual example here, but a report, an import or a resize is equally valid.

## 1. The flow

```
Browser ── POST /api/tickets/1/replies/ ──▶ Django ──▶ save reply to Postgres
                                              │
                                              ├──▶ put "notify reply 7" on Redis
                                              │
Browser ◀──────── 201 Created (fast) ─────────┘

                      Redis ──▶ Celery worker ──▶ send email
                   (the queue)    (separate process)
```

Three processes, with separate jobs:

| Process | Job |
|---|---|
| Django | Handles requests. Puts a message on the queue. Never sends the email. |
| Redis | Holds the queue (the *broker*). |
| Celery worker | Takes messages and does the slow work. |

The request returns as soon as the message is on the queue. That is the whole point, and it's what the rubric checks.

## 2. Setup

You started Redis in lesson 1 (`docker compose up -d`). Add the Celery app:

```python
# backend/config/celery.py
import os
from celery import Celery

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")

app = Celery("config")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()
```

```python
# backend/config/__init__.py
from .celery import app as celery_app

__all__ = ("celery_app",)
```

```python
# settings.py
CELERY_BROKER_URL = os.environ.get("CELERY_BROKER_URL", "redis://localhost:6379/0")
CELERY_TASK_TIME_LIMIT = 60                      # kill runaway tasks
CELERY_BROKER_CONNECTION_RETRY_ON_STARTUP = True
# If Redis is down, fail quickly instead of hanging the request:
CELERY_TASK_PUBLISH_RETRY_POLICY = {"max_retries": 1, "interval_start": 0, "interval_step": 0.2}

# Email: print to the terminal in dev, real SMTP in production (week 2)
EMAIL_BACKEND = os.environ.get("EMAIL_BACKEND", "django.core.mail.backends.console.EmailBackend")
DEFAULT_FROM_EMAIL = os.environ.get("DEFAULT_FROM_EMAIL", "support@example.com")
```

We don't set a result backend. Your task sends an email and nothing needs the return value, so there's one less thing to run. Add one only if a task's result must be read later.

### Run the worker

```bash
cd backend
celery -A config worker --loglevel=info
```

**On Windows**, Celery's default process pool doesn't work. Use the single-process pool for development:

```bash
celery -A config worker --loglevel=info --pool=solo
```

(In Docker, in week 2, the worker runs on Linux and you won't need this flag.)

You now have **three things running** while you develop: `runserver`, the worker, and `npm run dev`. Keep each in its own terminal.

## 3. Write the task

Add a field so each reply remembers whether its email has been sent. You will see why in a moment.

```python
# tickets/models.py
class Reply(models.Model):
    ticket = models.ForeignKey(Ticket, related_name="replies", on_delete=models.CASCADE)
    author = models.ForeignKey("accounts.User", on_delete=models.PROTECT)
    body = models.TextField()
    notified_at = models.DateTimeField(null=True, blank=True)   # when the email was sent
    created_at = models.DateTimeField(auto_now_add=True)
```

```python
# tickets/tasks.py
from celery import shared_task
from django.core.mail import send_mail
from django.utils import timezone
from .models import Reply


@shared_task(
    autoretry_for=(OSError,),        # SMTP and network errors are OSErrors
    retry_backoff=True,              # wait 1s, 2s, 4s, ... between tries
    retry_backoff_max=600,
    retry_jitter=True,
    max_retries=5,
)
def send_reply_notification(reply_id):
    reply = (
        Reply.objects.select_related("ticket__customer", "author")
        .filter(pk=reply_id)
        .first()
    )
    if reply is None or reply.notified_at is not None:
        return                                   # deleted, or already sent: do nothing

    customer = reply.ticket.customer
    send_mail(
        subject=f"New reply on: {reply.ticket.title}",
        message=f"{reply.author.username} replied:\n\n{reply.body}",
        from_email=None,                         # uses DEFAULT_FROM_EMAIL
        recipient_list=[customer.email],
    )
    Reply.objects.filter(pk=reply_id).update(notified_at=timezone.now())
```

Four habits are in that short function. Each prevents a real bug:

1. **Pass an ID, not an object.** Arguments are serialised to JSON, and a model instance isn't. An ID also means the task reads the *current* data, not data frozen at enqueue time.
2. **Load it again inside the task.** The row may have changed or been deleted since the message was queued. Handle `None`.
3. **Retry only what is worth retrying.** Network and SMTP failures are temporary. A bug in your code isn't, and retrying it five times wastes time.
4. **Make it idempotent.** A task can run more than once (a retry after a crash, a duplicate delivery). The `notified_at` check means the customer never gets two emails for one reply.

## 4. Trigger it safely

### The transaction trap

Here's the bug almost everyone writes first:

```python
reply = serializer.save()
send_reply_notification.delay(reply.id)      # ← looks fine, is a race
```

If the request is inside a database transaction (`ATOMIC_REQUESTS`, or a view wrapped in `atomic`), the task can reach the worker **before the transaction commits**. The worker looks for reply 7, doesn't find it yet, and does nothing. It will pass on your machine and fail in production, intermittently.

The fix is to enqueue only **after the commit**:

```python
from django.db import transaction

transaction.on_commit(lambda: send_reply_notification.delay(reply.id))
```

Outside a transaction, `on_commit` runs immediately, so it's always safe to use.

### What if Redis is down?

`.delay()` talks to Redis. If Redis is unreachable, it raises, and your user sees a 500 for a reply that was actually saved. The reply is in the database. Only the notification failed, so it shouldn't fail the request. Wrap it in one small helper that you use everywhere:

```python
# core/tasks.py  (or tickets/utils.py)
import logging
from django.db import transaction
from kombu.exceptions import OperationalError

logger = logging.getLogger(__name__)


def enqueue(task, *args):
    """Queue a task after the current transaction commits. Never fail the request."""
    def _send():
        try:
            task.delay(*args)
        except OperationalError:
            logger.exception("Could not queue %s%r", task.name, args)

    transaction.on_commit(_send)
```

```python
# tickets/views.py
class ReplyViewSet(viewsets.ModelViewSet):
    ...
    def perform_create(self, serializer):
        reply = serializer.save(author=self.request.user, ticket=self.get_ticket())
        if self.request.user.is_staff_role:           # only notify the customer about staff replies
            enqueue(send_reply_notification, reply.id)
```

This costs you a lost notification if Redis is down *at that moment*. That is a trade-off, and a good thing to name in your README. A more robust design (the "outbox" pattern) stores the pending work in the database and sweeps it periodically. That's a stretch goal, and it's what `notified_at` is already halfway to.

## 5. See it work, and prove the request doesn't wait

Add a deliberate delay to the task temporarily:

```python
import time
...
def send_reply_notification(reply_id):
    time.sleep(5)           # TEMPORARY, remove after the check
    ...
```

Then time the API call:

```bash
curl -s -o /dev/null -w "response in %{time_total}s\n" \
  -X POST http://localhost:8000/api/tickets/1/replies/ \
  -H "Authorization: Token <agent-token>" \
  -H "Content-Type: application/json" \
  -d '{"body": "Looking into it"}'
```

You should see a response in well under a second, and **five seconds later** the worker terminal prints the email (the console backend prints it there). That timing is your evidence for the milestone. Remove the `sleep`.

If the worker logs nothing, the usual causes are:

| Symptom | Cause |
|---|---|
| Nothing in worker log | Worker isn't running, or points at a different Redis (`CELERY_BROKER_URL`) |
| `Received unregistered task` | Task module isn't discovered. Check `autodiscover_tasks()` and that the app is in `INSTALLED_APPS` |
| Task runs but finds no row | You skipped `on_commit` (the transaction trap) |
| Worker crashes at start on Windows | Missing `--pool=solo` |
| Task code changes have no effect | The worker keeps old code in memory. Restart it |

## 6. Test it

Test **three separate things**, and don't mix them:

```python
# tickets/tests/test_tasks.py
from unittest import mock
from django.core import mail
from django.test import TestCase
from accounts.models import User
from tickets.models import Reply, Ticket
from tickets.tasks import send_reply_notification


class NotificationTaskTests(TestCase):
    def setUp(self):
        self.customer = User.objects.create_user("c", email="c@example.com", password="pw-12345-x")
        self.agent = User.objects.create_user("a", password="pw-12345-x", role="agent")
        self.ticket = Ticket.objects.create(title="Printer", description="x", customer=self.customer)
        self.reply = Reply.objects.create(ticket=self.ticket, author=self.agent, body="On it")

    # 1. The task itself: call it directly, it runs synchronously
    def test_task_sends_one_email_to_the_customer(self):
        send_reply_notification(self.reply.id)
        self.assertEqual(len(mail.outbox), 1)
        self.assertEqual(mail.outbox[0].to, ["c@example.com"])
        self.reply.refresh_from_db()
        self.assertIsNotNone(self.reply.notified_at)

    # 2. Idempotency: running twice must not send twice
    def test_task_is_idempotent(self):
        send_reply_notification(self.reply.id)
        send_reply_notification(self.reply.id)
        self.assertEqual(len(mail.outbox), 1)

    # 3. A missing row is not an error
    def test_task_ignores_deleted_reply(self):
        send_reply_notification(999999)
        self.assertEqual(len(mail.outbox), 0)
```

```python
# tickets/tests/test_reply_api.py
from unittest import mock
from rest_framework.test import APITestCase

class ReplyTriggerTests(APITestCase):
    # setUpTestData as in the permission tests ...

    # 4. The trigger: the API enqueues the task, with the right ID, after commit
    def test_staff_reply_enqueues_notification(self):
        self.client.force_authenticate(self.agent)
        with mock.patch("tickets.tasks.send_reply_notification.delay") as delay:
            with self.captureOnCommitCallbacks(execute=True):
                response = self.client.post(
                    f"/api/tickets/{self.ticket.id}/replies/", {"body": "On it"}, format="json"
                )
        self.assertEqual(response.status_code, 201)
        delay.assert_called_once_with(response.data["id"])

    # 5. A customer's own reply does not email the customer
    def test_customer_reply_does_not_enqueue(self):
        self.client.force_authenticate(self.customer)
        with mock.patch("tickets.tasks.send_reply_notification.delay") as delay:
            with self.captureOnCommitCallbacks(execute=True):
                self.client.post(
                    f"/api/tickets/{self.ticket.id}/replies/", {"body": "Thanks"}, format="json"
                )
        delay.assert_not_called()
```

Things to understand here:

- **Call a task directly to unit test it.** `send_reply_notification(id)` runs it as a normal function. No worker or Redis is needed.
- **Django's test runner swaps in an in-memory email backend**, so `mail.outbox` collects what would have been sent.
- **`captureOnCommitCallbacks(execute=True)`** is needed because Django's `TestCase` wraps each test in a transaction that never commits. Without it your `on_commit` callback never runs, and the "did it enqueue?" test silently proves nothing.
- **Patch `.delay`, not the task.** You want to verify that the API *asked* for the work. The task's own behaviour is already covered by tests 1 to 3.
- **A test for "Redis is down"** is a good extra. Patch `.delay` with `side_effect=OperationalError` and assert the request still returns 201.

## Choosing your own task

The email is the demo, and your project needs its own trigger. Some examples that satisfy the capability:

| Domain event | Task |
|---|---|
| Booking confirmed | Send confirmation, and schedule a reminder |
| File uploaded | Generate a thumbnail, or scan it |
| Order placed | Update stock levels, and email a receipt |
| Admin clicks "export" | Build a CSV, store it in object storage, email the link |
| CSV uploaded | Import and validate the rows |

Good tasks are **slow, can fail on their own, or involve something outside your app**. If it takes 5 milliseconds and can't fail, it doesn't belong in Celery.

## Apply to your project

- [ ] Celery app configured, worker runs, broker URL comes from the environment
- [ ] One task triggered by a real event in your domain
- [ ] The task takes an ID, reloads the row, handles a missing row, and is idempotent
- [ ] Triggered through `on_commit`, with Redis-down handled (the `enqueue` helper)
- [ ] Retries with backoff for temporary failures
- [ ] Timing evidence that the request doesn't wait (the `sleep` check)
- [ ] Tests: the task, idempotency, missing row, the trigger, and no trigger when it shouldn't fire

## Key Takeaways

- **The request returns once the message is queued.** The worker does the slow part.
- **Pass IDs, reload inside the task, and make it idempotent.** Tasks run more than once.
- **Enqueue with `on_commit`.** Otherwise the worker may look for a row that isn't saved yet.
- **A broker outage shouldn't be a user error.** Catch it, log it, and name the trade-off.
- **Test the task and the trigger separately,** and remember `captureOnCommitCallbacks`.
- **On Windows, run the worker with `--pool=solo`** for development.

Next: your dashboard is slow because it recounts the same data on every request. You'll cache it, and the hard part, keeping it correct.
