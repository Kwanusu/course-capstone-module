---
title: "Debugging Production (Optional)"
---

# Debugging Production (Optional)

When something breaks in production, you can't run the debugger, add `print` statements and restart. You have logs, a few commands and a clear head. This optional lesson gives you a method, a toolbox, and a lab where you break your own system on purpose and diagnose it.

You've already seen general Django debugging in the Django course (*Common Errors and Debugging*). This is about the **deployed** system: where it fails differently, and where your week 2 and 3 work pays off.

## 1. A method that works

Under stress, people guess. Don't. Follow the request.

1. **What exactly is the symptom?** Not "it's broken", but "the ticket list returns 502 for everyone since 14:10".
2. **What changed?** A deploy, a config change, a certificate renewal, a full disk? Check `releases.log` first.
3. **Which layer?** Walk the request path from the outside in, and find the first place it fails.
4. **Read the evidence** in that layer: its logs and its state.
5. **Change one thing,** then check whether the symptom changed.
6. **Write down** what it was, so that it's quicker next time.

### Walk the path, outside in

| Layer | Check | Command |
|---|---|---|
| **DNS** | Does the name point at the server? | `dig +short yourdomain.com` |
| **Network and firewall** | Can I reach port 443? | `nc -zv yourdomain.com 443` |
| **TLS** | Is the certificate valid and unexpired? | `curl -vI https://yourdomain.com 2>&1 \| grep -iE "expire\|subject\|SSL"` |
| **NGINX** | Does it answer, and what does it say? | `curl -I https://yourdomain.com/` and `docker compose logs --tail=50 web` |
| **The static app** | Does `/` serve the React app? | `curl -sI https://yourdomain.com/ \| head -1` |
| **The proxy to Django** | Does `/api/health/` answer? | `curl -i https://yourdomain.com/api/health/` |
| **Django** | Is it healthy, and what does it log? | `docker compose ps` and `docker compose logs --tail=100 backend` |
| **Postgres and Redis** | Are they up and reachable? | `docker compose ps`, then `docker compose logs db` |
| **The worker** | Is it running, and is the queue draining? | `docker compose logs worker` and `docker compose exec redis redis-cli llen celery` |
| **The host** | Memory, disk, load? | `free -h`, `df -h /`, `docker stats --no-stream` |

The first layer that fails is where to dig. A `502` means NGINX works and Django doesn't. A timeout means the network or the firewall. A certificate error means TLS. This single idea saves hours.

## 2. The toolbox

```bash
# What is running, and is it healthy?
docker compose ps
docker inspect --format '{{.State.Health.Status}}' $(docker compose ps -q backend)

# Logs: recent, following, and one request by its ID
docker compose logs --tail=100 backend
docker compose logs -f --since 5m backend worker
docker compose logs --since 10m web backend | grep <request-id>

# Why did a container exit?
docker compose ps -a
docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}}' $(docker compose ps -aq backend)
#   OOMKilled true  =  it ran out of memory

# A shell inside a service
docker compose exec backend sh
docker compose exec backend python manage.py shell
docker compose exec db psql -U app -d app

# Settings the container really sees (careful: this prints secrets. Don't paste it anywhere)
docker compose exec backend env | grep -E "DJANGO_(DEBUG|ALLOWED)"

# What the pipeline did
cat ~/app/releases.log
cat ~/app/.current_release
```

And two cautions for working on a live server:

- **Don't paste secrets** into a chat, a ticket or a screenshot. `env` output and `.env` files contain them. Redact before sharing.
- **Prefer read-only commands first.** Look before you change anything. Know what a command does before you run it. `down -v` and `rm` don't ask twice.

## 3. Common failures, by symptom

| Symptom | Where to look | Usual cause |
|---|---|---|
| Site doesn't load at all | DNS, then port 443 | DNS changed or expired, firewall rule, the server is off |
| **Certificate error** in the browser | `curl -vI` | Certificate expired (renewal failed), or staging certificate still in use |
| **502 Bad Gateway** | `docker compose ps`, backend logs | Backend crashed or is still starting, or listening on the wrong port |
| **504 Gateway Timeout** | Backend logs, `docker stats` | A very slow request, an overloaded server, or a deadlocked worker |
| `400 Bad Request` for every page | Backend log: `DisallowedHost` | The domain isn't in `ALLOWED_HOSTS` |
| `403 CSRF verification failed` | Admin or form POSTs | `CSRF_TRUSTED_ORIGINS` or `X-Forwarded-Proto` missing |
| `500 Internal Server Error` | Backend log: the traceback | A code bug, a missing migration, a missing environment variable |
| Admin has no CSS | `/static/` returns 404 | `collectstatic` failed, or WhiteNoise isn't configured |
| **Uploads fail** | Backend log | Wrong bucket keys (`AccessDenied`), `413` from NGINX (file too big), or `FILE_STORAGE` unset |
| **Emails never arrive** | Worker log | The worker is stopped, SMTP credentials are wrong, or the task isn't being queued |
| Tasks queued but never run | `llen celery`, worker log | Worker down or stuck, or it points at a different Redis |
| Health returns 503 | The `checks` in the response body | Database or Redis down |
| Everything slow | `docker stats`, `df -h`, `free -h` | Out of memory (swap thrashing), full disk, CPU saturated |
| **Container keeps restarting** | `docker compose logs`, exit code | A crash on start: missing env var, failed migration, port clash |
| Deploy failed with `manifest unknown` | The workflow log | The image wasn't built, or the tag or prefix is wrong |
| Data is missing after a deploy | `docker volume ls` | A volume was removed (`down -v`), or the wrong database was used |
| `no space left on device` | `df -h`, `docker system df` | Logs not rotated, or old images and backups piling up |

### Reading a Django traceback in the logs

Read it **from the bottom up**. The last line is the error and its message. The lines above it are the path your code took to get there. Find the **last line that mentions your own code** (not Django's), since that's usually where the cause is.

```
Traceback (most recent call last):
  File "/usr/local/lib/python3.13/site-packages/django/core/handlers/exception.py", line 55, ...
  File "/app/tickets/views.py", line 41, in perform_create        ← your code
    enqueue(send_reply_notification, reply.id)
  File "/app/core/tasks.py", line 12, in enqueue                    ← your code
    ...
KeyError: 'EMAIL_HOST'                                              ← the cause
```

Here the answer is on the last line: a missing environment variable. A migration error, a `DoesNotExist`, an `OperationalError` all read the same way.

## 4. Lab: break it, predict it, diagnose it

Break your own system in controlled, reversible ways, and practise finding the cause. **Predict the symptom before you check**, and that's where you learn the most.

Do this when nobody else is using the site (not before a demo). For each fault: write down what you expect to see, break it, check your prediction, diagnose using only logs and the commands above, then **repair it** and confirm the site is healthy.

| # | Break it | Predict | Diagnose with | Repair |
|---|---|---|---|---|
| 1 | `docker compose stop worker`, then trigger your Celery task | Request works, no email or result. What happens to the queue? | `llen celery`, worker logs | `docker compose start worker`. Do the queued tasks run? |
| 2 | `docker compose stop redis` | Health 503. What about your cached endpoint? Your tasks? | `/api/health/`, backend logs | `docker compose start redis` |
| 3 | `docker compose stop backend` | NGINX returns an error. Which one? | `curl -i`, web logs | `docker compose start backend` |
| 4 | In the server's `.env`, change `DJANGO_ALLOWED_HOSTS` to a wrong domain, then `docker compose up -d` | Which status code, and what does the log say? | Backend logs: `DisallowedHost` | Restore the value and recreate |
| 5 | In `.env`, corrupt `S3_SECRET_ACCESS_KEY`, recreate the backend, and upload a file | The upload fails. How, and what does the log say? | Backend logs: `SignatureDoesNotMatch` or `AccessDenied` | Restore the key and recreate |

Copy `.env` first (`cp .env .env.backup`) so that you can put it back exactly. Remember that `docker compose restart` doesn't re-read `.env`, so use `docker compose up -d` after changing it.

**Stretch faults (do these deliberately, on your own system only):**

- Deploy a release that fails its health check (lesson 2, drill A) and read the rollback in the logs
- Fill in a wrong `POSTGRES_PASSWORD` in `.env` and recreate the backend
- Make a deploy fail by pushing a migration that errors (on a copy of the database, never your only one)

## 5. After an incident: a short write-up

Every real failure teaches you something, but only if you write it down. Keep it to half a page. This is a "post-incident review", and the point is to learn, not to blame.

```markdown
# Incident: <short title>   (<date>)

## What happened
Two or three sentences. Who or what was affected, and for how long.

## Timeline
- 14:10  First sign (alert, user report)
- 14:14  What I checked first
- 14:25  Found the cause
- 14:31  Fixed, and how I confirmed

## Cause
The real reason, not just the symptom.

## What worked, what didn't
Which check or tool found it quickly. What slowed me down.

## What I'll change
One or two concrete things: a new alert, a test, a line in the runbook.
```

Add what you learn to `docs/runbook.md`. If you do this lab, your write-up of one of the faults is good material for your defence, because it shows you've operated the system and not just built it.

## Apply to your project

- [ ] You can walk the request path from DNS to the database, with a command for each layer
- [ ] You've done the five-fault lab, with predictions written down first
- [ ] You can read a Django traceback from the bottom up
- [ ] You know where `releases.log`, the logs, and each service's state are
- [ ] One incident write-up (even of a practice fault), and a line or two added to your runbook

## Key Takeaways

- **Follow the request outside in.** The first failing layer is where to look.
- **Ask what changed.** Most incidents follow a deploy or a configuration change.
- **A 502 means the proxy works and the app doesn't.** The status code tells you the layer.
- **Predict before you check.** It's how you build a mental model of your system.
- **Read first, change second, and protect secrets** when you share anything.
- **Write it down.** The second time is faster than the first.

Next, demo day.
