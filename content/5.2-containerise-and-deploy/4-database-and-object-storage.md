---
title: Production Database and Object Storage
---

# Production Database and Object Storage

Two things in your project hold data that matters: the **database** and the **uploaded files**. Containers are disposable, and a server can disappear, so neither can live only on a container's disk. This lesson decides where each lives in production, how it's protected, and produces **decision records #3 (database hosting) and #4 (file storage)**.

## Part 1: The database

### 1. Where should Postgres run?

| | A. Postgres container on your VPS | B. Managed Postgres service |
|---|---|---|
| **What it is** | The `db` service in your Compose file | A database run by a provider, outside your server |
| **Setup** | Already done | Create an instance, network rules, a user |
| **Backups** | **You** design, store and test them | Provided (automatic snapshots), but restores still need testing |
| **Updates and patching** | You | Provider handles some of it |
| **Failure of your VPS** | Database goes down with it | Database keeps running |
| **Cost** | Included in the VPS, plus your time | A separate monthly fee, often as much as the server |
| **Latency** | Zero (same machine) | Network hop |

> **Managed doesn't mean maintenance-free.** You still design the schema, manage users and network access, and test restores. And **a backup that has never been restored is an assumption, not a recovery plan.**

Both are acceptable for the capstone. The brief asks you to **justify the choice and document your backup approach**. For many projects at this scale, a container with a well-tested backup is a sound choice, and a managed database is a sound choice too. What isn't acceptable is a container with no backup.

### 2. How much loss can you accept? (RPO and RTO)

Two numbers describe what failure your project can tolerate:

| Term | Meaning | Drives |
|---|---|---|
| **RPO**: recovery point objective | How much recent data can you afford to lose? | How often you back up |
| **RTO**: recovery time objective | How long can the site be down? | How fast and practised your restore must be |

If losing a day of data is acceptable, a nightly backup meets your RPO. If it isn't, you need backups more often, or a managed service with point-in-time recovery. **Write your two numbers down.** They are the requirements your decision record is judged against.

### 3. Keep it private

Whichever you choose, the database must **not be reachable from the internet**:

- **Container:** it has no `ports:` in production (you set that up in lesson 3). Only other containers can reach it.
- **Managed:** use the provider's network rules to allow connections **only from your server's IP**, and require encryption.

Allow encrypted connections explicitly in settings, so that a managed database is never reached in plain text:

```python
# settings.py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ["POSTGRES_DB"],
        "USER": os.environ["POSTGRES_USER"],
        "PASSWORD": os.environ["POSTGRES_PASSWORD"],
        "HOST": os.environ.get("POSTGRES_HOST", "localhost"),
        "PORT": os.environ.get("POSTGRES_PORT", "5432"),
        "OPTIONS": {"sslmode": os.environ.get("POSTGRES_SSLMODE", "prefer")},
    }
}
```

Set `POSTGRES_SSLMODE=require` in production if your database is managed. (The container on your own Compose network doesn't offer TLS, and the traffic never leaves the machine, so `prefer` is fine there.)

**If you choose a managed database:** set `POSTGRES_HOST` (and port, user, password, SSL mode) in the server's `.env`, and stop running the `db` service in production. Remove it from the stack you start, and remove the `depends_on: db` from `backend` and `worker`. Your decision record should mention both changes. The rest of this part, backups, applies to you too, as a second copy that **you** control.

### 4. Backups you can restore

For the container option, back up with `pg_dump` and copy the result **off the server**. A backup that sits on the disk that just failed is worth nothing.

Save this as `scripts/backup.sh`:

```sh
#!/bin/sh
# Dump Postgres and copy the dump to a separate bucket. Run on the server, from cron.
set -eu

cd "$(dirname "$0")/.."                       # the project directory
set -a; . ./.env; set +a                      # load settings (COMPOSE_FILE selects the prod stack)

BACKUP_DIR="${BACKUP_DIR:-$HOME/backups}"
STAMP="$(date -u +%Y%m%dT%H%M%SZ)"
FILE="app-$STAMP.dump"
mkdir -p "$BACKUP_DIR"

echo "==> Dumping database"
docker compose exec -T db sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --format=custom' \
  > "$BACKUP_DIR/$FILE"

# An empty or tiny file means the dump failed, even if the command "succeeded"
if [ "$(wc -c < "$BACKUP_DIR/$FILE")" -lt 1000 ]; then
  echo "Backup is suspiciously small. Aborting." >&2
  rm -f "$BACKUP_DIR/$FILE"
  exit 1
fi

echo "==> Copying off the server"
docker run --rm \
  -e AWS_ACCESS_KEY_ID="$BACKUP_ACCESS_KEY_ID" \
  -e AWS_SECRET_ACCESS_KEY="$BACKUP_SECRET_ACCESS_KEY" \
  -e AWS_DEFAULT_REGION="${BACKUP_REGION:-auto}" \
  -v "$BACKUP_DIR":/backups:ro \
  amazon/aws-cli s3 cp "/backups/$FILE" "s3://$BACKUP_BUCKET/backups/$FILE" \
  ${BACKUP_ENDPOINT_URL:+--endpoint-url "$BACKUP_ENDPOINT_URL"}

echo "==> Removing local copies older than 7 days"
find "$BACKUP_DIR" -name 'app-*.dump' -mtime +7 -delete

echo "==> Done: $FILE"
```

Points that matter:

- **`--format=custom`** gives a compressed dump that `pg_restore` can restore selectively.
- **The size check** catches the quiet failure where a dump is created but empty.
- **A separate bucket with separate credentials.** If your application's keys leak, an attacker shouldn't also be able to delete your backups. Ideally these credentials can only *write* to the backup bucket.
- **The AWS CLI runs in a container**, so there's nothing to install on the server. It also works with R2 through `BACKUP_ENDPOINT_URL`.
- **`COMPOSE_FILE`** in `.env` makes `docker compose exec` talk to the production stack (lesson 6 sets this up).
- **Local copies are pruned.** Set a **retention rule on the bucket** too (for example, delete after 30 days), because backups that grow forever eventually cost real money.

Run it by hand once, then schedule it:

```bash
chmod +x scripts/backup.sh
./scripts/backup.sh

crontab -e
# every night at 02:00 server time, with a log you can read:
0 2 * * * /home/deploy/app/scripts/backup.sh >> /home/deploy/backup.log 2>&1
```

A silent cron job that has been failing for a month is worse than no job, because you think you're protected. Check `backup.log`, and look at the bucket after the first night.

### 5. The restore drill

This is the part that makes it a recovery plan. Restore the latest dump into a **throwaway** database and check it:

```bash
# 1. Get the dump (from the bucket, to prove the off-server copy works).
#    Set FILE to the dump's name first, e.g. FILE=app-20260301T020000Z.dump
docker run --rm -e AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY -e AWS_DEFAULT_REGION=auto \
  -v "$PWD":/out amazon/aws-cli s3 cp "s3://$BACKUP_BUCKET/backups/$FILE" /out/restore.dump \
  --endpoint-url "$BACKUP_ENDPOINT_URL"

# 2. Start a scratch Postgres of the SAME major version
docker run -d --name pg-scratch -e POSTGRES_PASSWORD=scratch postgres:16-alpine
docker cp restore.dump pg-scratch:/tmp/restore.dump

# 3. Restore into it
docker exec pg-scratch pg_restore -U postgres -d postgres --no-owner /tmp/restore.dump

# 4. Check it: do the row counts match production?
docker exec pg-scratch psql -U postgres -c "SELECT count(*) FROM tickets_ticket;"

# 5. Clean up (this removes ONLY the scratch container)
docker rm -f pg-scratch
```

Compare the count with the same query against your real database. **Time the whole thing** and write down the date and duration. That figure is your real RTO, and it's usually longer than you'd guess. Repeat the drill on a schedule (the week 3 rubric asks you to show one).

> A replica or a managed service's high availability is **not** a backup. They faithfully copy an accidental `DELETE`. Only a point-in-time copy lets you go back.

### 6. Decision record #3

Use the [template](../../brief/decision-record-template.md). It should include your RPO and RTO and how your backup design meets them, both options considered with real numbers, what a restore costs in time, and a review trigger such as "restore takes longer than the RTO", or "data above N GB".

## Part 2: Uploaded files

In week 1 your files went to a folder. A server's disk is the wrong place for them in production: it is lost when the server is, it can't be shared between several servers, and it fills up. **Object storage** (S3, or Cloudflare R2) stores files as objects in a bucket, outside your server.

### 7. S3 or R2?

Both speak the **same S3 API**, so one Django backend (`django-storages`) works with either. Only the endpoint and keys change. The decision is about terms and fit, and you compare them on the providers' **current official pricing pages**:

| Compare | Questions to answer from the provider's page |
|---|---|
| Storage price | Per GB per month, in your region |
| Request pricing | Cost per thousand reads and writes |
| **Egress** | What does it cost to move data *out*? This is the term that often decides it for downloads |
| Free allowance | What's included before you pay? |
| Fit with the rest of your setup | Account you already have? Same provider as your DNS or server? |

**Don't assume one is always cheaper.** Estimate your own quantities (files per month, average size, downloads per month) and multiply by the provider's prices. Record the **date, region and currency**.

### 8. Keep the bucket private, with least privilege

Rules that don't change:

- **Block all public access.** A file being reachable by anyone with the URL has to be a product decision, and for attachments to private records it almost never is.
- **Least privilege.** The application's credentials need permission to put, get and delete objects **in this bucket only**. Not to list every bucket, not to change policies, not to create users. An example policy (AWS S3 syntax, and R2 has an equivalent token scope):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject"],
    "Resource": "arn:aws:s3:::myproject-prod-files/*"
  }]
}
```

- **A separate bucket (and credentials) for each environment.** Development must never be able to touch production files. Production uses `myproject-prod-files`, and you can use a different one or local files in development.
- **Never put keys in the front end, in git, or in a screenshot.** They live in the server's `.env`.

### 9. Finish the storage switch

In week 1 you designed the switch, and now you complete it:

```bash
pip install django-storages boto3          # add both to requirements.txt
```

```python
# settings.py
import sys
from django.core.exceptions import ImproperlyConfigured

TESTING = len(sys.argv) > 1 and sys.argv[1] == "test"      # `python manage.py test`
FILE_STORAGE = os.environ.get("FILE_STORAGE", "local")

if FILE_STORAGE == "s3":
    STORAGES["default"] = {
        "BACKEND": "storages.backends.s3.S3Storage",
        "OPTIONS": {
            "bucket_name": os.environ["S3_BUCKET"],
            "region_name": os.environ.get("S3_REGION", "auto"),
            "endpoint_url": os.environ.get("S3_ENDPOINT_URL") or None,   # set for R2, empty for S3
            "access_key": os.environ["S3_ACCESS_KEY_ID"],
            "secret_key": os.environ["S3_SECRET_ACCESS_KEY"],
            "querystring_auth": True,        # files are private: URLs are signed
            "querystring_expire": 300,       # a signed URL works for 5 minutes
            "file_overwrite": False,         # never silently replace an object
            "default_acl": None,             # no per-object public flags
            "signature_version": "s3v4",
        },
    }
elif not DEBUG and not TESTING:
    raise ImproperlyConfigured("Production must use FILE_STORAGE=s3, not local disk.")
```

That last guard stops the mistake of deploying with the local backend, where uploads would be saved on the container's disk and silently lost on the next rebuild. A deploy that fails loudly is better than one that loses files quietly.

The `not TESTING` part keeps your test runs working, including the ones your CI pipeline will run in week 3, where `DEBUG` is off and no bucket exists. (If you use `pytest` instead of `manage.py test`, set the same flag another way, for example an environment variable that CI sets.)

Your server's `.env` gets:

```bash
FILE_STORAGE=s3
S3_BUCKET=myproject-prod-files
S3_REGION=auto                                  # S3: your region, e.g. eu-west-1
S3_ENDPOINT_URL=https://<account-id>.r2.cloudflarestorage.com   # R2 only. Leave empty for S3
S3_ACCESS_KEY_ID=...                            # real values only on the server
S3_SECRET_ACCESS_KEY=...
```

Add the names (no values) to `.env.example`. Your `FileField` and serializers don't change at all. That is the payoff of designing the switch in week 1.

### 10. Private files and signed URLs

With `querystring_auth: True`, `file.url` returns a **signed, expiring URL**, which looks like this:

```
https://<endpoint>/myproject-prod-files/attachments/ab12....pdf?X-Amz-Algorithm=...&X-Amz-Expires=300&X-Amz-Signature=...
```

The bucket itself refuses an unsigned request. Your API decides who gets a signed URL (only users allowed to see that ticket, which is the permission matrix from week 1), and the URL stops working after five minutes. This also means your API has to generate the URL **each time**, not store it, because a stored URL expires.

Note the limits of this. Anyone who has the URL can use it until it expires, so keep the expiry short. And if you need something stricter (a per-user audit trail), you'd stream the file through your app instead, at the cost of your server's bandwidth.

### 11. Two systems, so partial failure is normal

The database and the bucket have no shared transaction. When an upload is saved, the file goes to the bucket and the reference goes to the database, and either can fail on its own:

- **File stored, database save fails:** you have an *orphan* file in the bucket, which costs a few cents of storage.
- **Database row saved, file missing:** a *dangling reference*, which breaks a page for a real user.

Prefer the first. **Write the object first, commit the row second.** Django's `FileField` does this order for you on save. Note in your README that orphans can occur and how you'd clean them (a periodic job that compares the bucket's keys with the database, or a lifecycle rule on a `tmp/` prefix).

### 12. Prove it works in production

You'll do this live in the milestone, but you can check the rules now against a test bucket:

- [ ] Upload through the API. The object **appears in the bucket**, with a random name
- [ ] The API returns a signed URL that downloads the file
- [ ] The same URL **without the signature** returns an error (the bucket is private)
- [ ] After the expiry, the signed URL stops working
- [ ] A user without access to the ticket gets **no URL** (your permission matrix)
- [ ] Starting Django with `DEBUG=0` and `FILE_STORAGE=local` **refuses to start**

### 13. Decision record #4

Compare **S3 and R2** (or another S3-compatible store) for your project, using your own estimated quantities (storage, requests, egress) and the official prices with their date. Include the access model (private, signed URLs, expiry), why you chose it, the failure behaviour in section 11, and a review trigger such as "monthly egress above N GB" or "storage above N GB".

## Gotchas

| Symptom | Likely cause |
|---|---|
| Backend fails to start in production with `ImproperlyConfigured` | `FILE_STORAGE` isn't `s3`. That's the guard working |
| `AccessDenied` or `403` on upload | The key's policy doesn't allow `PutObject` on that bucket, or the wrong bucket name |
| `SignatureDoesNotMatch` | Wrong secret, extra whitespace in `.env`, or an endpoint and region that don't match the provider |
| Uploads work but downloads fail | Policy lacks `GetObject`, or the signed URL has expired |
| Files vanish after a deploy | Production was running with local storage (the guard prevents this) |
| The restore drill fails with a version error | The scratch Postgres is an older major version than the dump |
| Backup runs but the bucket is empty | The off-server copy failed. Read `backup.log` and fix the credentials |
| Backup credentials can't write | Used the app's keys against the backup bucket, or the reverse |

## Apply to your project

- [ ] RPO and RTO written down for your project
- [ ] Database hosting chosen (container or managed), with the database not reachable from the internet
- [ ] `POSTGRES_SSLMODE` in settings and `.env.example`
- [ ] `scripts/backup.sh` working, scheduled with cron, and the log checked
- [ ] A **restore drill done**, with date and duration recorded
- [ ] A private bucket with least-privilege credentials, separate from the backup bucket
- [ ] `django-storages` configured, with the `FILE_STORAGE` guard
- [ ] Signed URLs working, and unsigned access refused
- [ ] Decision records #3 and #4 drafted, with dated prices and review triggers

## Key Takeaways

- **Decide your RPO and RTO first.** They tell you how good your backups have to be.
- **A backup that has never been restored is an assumption.** Run the drill and time it.
- **Back up off the server, with separate credentials.**
- **The database is never published to the internet.**
- **Object storage keeps files off your disk.** Keep the bucket private and use short-lived signed URLs.
- **Least privilege:** the app's keys can't do more than the app needs.
- **Make production refuse to run with local file storage.**
- **Compare S3 and R2 on your own numbers,** with egress included and the prices dated.

Next, you'll prepare the server these containers will run on.
