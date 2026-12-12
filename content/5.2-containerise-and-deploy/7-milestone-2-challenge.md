---
title: "Milestone 2 Challenge: Live on the Internet"
---

# Milestone 2 Challenge: Live on the Internet

## Objective

Your project is live at your own domain over HTTPS, every part runs in a container, uploaded files live in object storage, and each infrastructure choice is written down and justified.

This is the milestone, not a new lesson. Lessons 1 to 6 contain everything you need. You are checked against the [Milestone 2 rubric](../../rubrics/milestone-2-deploy.md), so read it before you start and again before you submit, since it is the exact list the instructor will use.

## Before you start

- [ ] Milestone 1 passed, or the gaps are fixed. **Deployment makes bugs harder to find, so don't deploy broken code.**
- [ ] The full stack works locally: `docker compose up --build` and the lesson 3 checklist
- [ ] You have a server (lesson 5), a domain (lesson 6), and buckets (lesson 4)

## What to build and prove

Each item matches a row in the rubric. Rows marked ★ must reach **Meets** to pass.

### 1. Container images ★
The backend image and the multi-stage web image build cleanly. No `.env` or secrets are inside an image, and `.dockerignore` files exist. *(Lesson 2)*

### 2. The Compose stack ★
`docker compose up` starts nginx, backend, Postgres, Redis and the worker from a **fresh clone**. Data survives a restart. Development and production use different settings (`compose.override.yaml`, `compose.prod.yaml` and the server's own `.env`). *(Lesson 3)*

### 3. Live over HTTPS ★
Your own domain loads over HTTPS with a **valid** Let's Encrypt certificate (not a staging one). HTTP redirects to HTTPS. *(Lesson 6)*

### 4. NGINX behaviour ★
NGINX serves the React app at `/`. Refreshing a deep link such as `/tickets/1` works. `/api/` and `/admin/` reach Django. *(Lessons 3 and 6)*

### 5. Roles work in production ★
Register or log in as **two different roles** on the live site, and use each one's main action. *(Your week 1 work, now live)*

### 6. Object storage ★
In production, files go to S3 or R2 by configuration alone. An uploaded file **appears in the bucket**. The bucket is private, the credentials are least-privilege, and downloads use signed URLs. *(Lesson 4)*

### 7. The database in production ★
Postgres runs as a container (with a documented backup **and a restore you have actually tested**) or as a managed service. It's not reachable from the internet. *(Lesson 4)*

### 8. Server hardening ★
SSH uses keys with password login disabled. The firewall allows only 22, 80 and 443. You deploy as a non-root user. *(Lesson 5)*

### 9. Async work in production ★
The Celery worker runs in the production stack. You trigger the task from the live site and show the result. *(Lessons 3 and 4)*

### 10. Decision records 2 to 4 ★
Compute and hosting, database hosting, and file storage. Each names at least two real alternatives, estimates the cost with quantities and a dated source, and says why this fits **your** project. *(Lessons 1 and 4)*

### 11. Secrets in production
Secrets live only in the server's `.env` (mode `600`). `DEBUG` is off. `ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS` name your real domain. *(Lesson 6)*

## Collect your evidence

Keep these as you go and put them in your README or a `docs/` folder. The instructor will ask you to show several live.

| Rubric row | Evidence |
|---|---|
| Images | `docker images` sizes, and the `ls -a /app` and `whoami` checks |
| Live over HTTPS | `curl -I https://yourdomain/` and `curl -I http://yourdomain/` output |
| NGINX | `curl -I https://yourdomain/tickets/1` returning 200 |
| Object storage | A screenshot of the object **in your bucket**, and the signed-URL check |
| Database | The **restore drill**: date, how long it took, and the row counts that matched |
| Hardening | `sudo sshd -T` output and `sudo ufw status verbose` |
| Ports closed | `nc -zv` from your laptop against 5432, 6379 and 8000 |
| Decision records | Files in your repository under `docs/decisions/` |

### Prove the ports are closed, from outside

This is the check people most often skip, because it only works from your laptop and not from the server:

```bash
nc -zv <SERVER_IP> 22       # open
nc -zv <SERVER_IP> 80       # open
nc -zv <SERVER_IP> 443      # open
nc -zv <SERVER_IP> 5432     # must fail
nc -zv <SERVER_IP> 6379     # must fail
nc -zv <SERVER_IP> 8000     # must fail
```

## Do a clean-slate test

Before you ask for the check, prove you can rebuild from nothing. A deployment that only works because of leftover state on your server isn't reproducible.

**Locally** (this deletes your *local* database, which is the point):

```bash
docker compose down -v
docker compose up --build
```

Everything should come up with no manual steps beyond creating a user.

**On the server**, confirm a fresh clone works. In a different folder:

```bash
git clone git@github.com:<you>/<repo>.git /tmp/fresh-check
ls /tmp/fresh-check            # no .env here: it is not in git
```

If your README says nothing about creating `.env`, a teammate couldn't deploy your project. Add what's missing: every variable, in `.env.example`, with no values.

## Live check script

The instructor checks live, in about ten minutes. Practise this sequence:

1. Open `https://yourdomain/` in a private window. Show the padlock.
2. Refresh on a deep link.
3. Log in as role A. Perform the main action. Log in as role B. Perform theirs.
4. Upload a file. Show it **in the bucket**. Show that the unsigned URL is refused.
5. Trigger your Celery task. Show `docker compose logs worker`.
6. `docker compose ps` on the server: everything healthy.
7. From your laptop: `nc -zv` against the three ports that must be closed.
8. `sudo sshd -T | grep -E "passwordauthentication|permitrootlogin"`.
9. Describe your backup and show the restore drill result.

## Submission

Submit:

- **The live URL** and **your repository**.
- **`README.md`** updated with: how to deploy from a bare server (the steps you actually followed), every environment variable (names only), and your evidence.
- **`docs/decisions/`** with decision records 2, 3 and 4.
- **Your `compose.yaml`, `compose.override.yaml`, `compose.prod.yaml`, both NGINX configs and `scripts/backup.sh`.**
- **No `.env`**, and no secrets anywhere. Check:

```bash
git status
git check-ignore -v .env
git log --all -p -S "S3_SECRET_ACCESS_KEY=" -- . ':!*.example'     # should show nothing real
```

> **Leave the server running until you've been checked and have defended it in week 3.** Then see your provider's billing page, delete what you no longer need (the server, the static IP, snapshots and buckets), and check that nothing is still being billed. Forgetting this is the most common source of surprise bills.

## Common reasons for a "not yet"

| What goes wrong | Where to look |
|---|---|
| The site loads over HTTP but not HTTPS | Lesson 6, sections 3 and 6. DNS, ports and certificate logs |
| The browser warns about the certificate | You're still on the **staging** certificate. Lesson 6, section 6 |
| A deep link refresh gives 404 | The `try_files` fallback in NGINX. Lesson 3, section 3 |
| The admin gives a CSRF error | `SECURE_PROXY_SSL_HEADER` and `CSRF_TRUSTED_ORIGINS`. Lesson 6, section 4 |
| Uploads work, but files are on the server, not the bucket | `FILE_STORAGE` isn't `s3` in the server's `.env` |
| The bucket is public, or downloads work without a signature | Lesson 4, sections 8 and 10 |
| The database port answers from the internet | A `ports:` entry for `db` in the shared or production file. Lesson 3 |
| "I have backups" but no restore was tested | Lesson 4, section 5. Do the drill and record the time |
| Password login to the server still works | Lesson 5, section 4. The file name and `sshd -T` |
| A decision record with no numbers or no alternative | The [template](../../brief/decision-record-template.md), and lesson 1's weak-record table |
| The worker isn't running, and tasks silently never happen | `docker compose ps` and `docker compose logs worker` |
| A secret appears in git history | Replace the secret first. Deleting the commit isn't enough |

## If you're behind

Get **something live first**, then improve it. A deployed project with a rough NGINX config and staging certificates is much easier to fix than a perfect one that only exists on your laptop. The order that works:

1. Server up and locked down (lesson 5)
2. Domain pointing at it (lesson 6, section 2)
3. Stack running on the server, over HTTP if you must
4. HTTPS with staging, then real, certificates
5. Object storage and the backup
6. Decision records, while the details are fresh

Ask for help early. Every learner hits the same few problems (DNS delay, firewalls, the CSRF error), and someone has probably seen yours.

Good luck!
