# Lesson Map

Sources: **DJ** = `course-django-backend-dev`, **CC** = `course-cloud-computing`. Action: **Copy** (light edits), **Trim** (cut to what the capstone needs), **Merge** (combine sources), **New** (write from scratch).

Learners build from scratch, each on a project of their own choosing. There is no starter repo. Lessons are short, and most of each week is build time against the capstone brief and the learner's approved proposal.

**Teaching rule:** lessons stay project-agnostic. Each shows the technique on a small running example (a ticketing app, kept as the instructor's worked example) and ends with a "apply to your project" checklist. Examples never assume a learner's domain, and nothing in a lesson should only work for tickets.

## 5.1 Build and integrate

| # | Lesson | Source | Action | Notes |
|---|---|---|---|---|
| 1 | Planning your project: proposal, stories, data model, API contract | brief | New | Short. Learners finish the proposal (approved by instructor), then produce an ERD and endpoint list. Includes scoping and what to cut. |
| 2 | Django API checkpoint: roles and permissions | DJ 2.4, 3.1, 3.4 | New (recap) | Checklist and gotchas, not re-teaching. Points back to earlier lessons. |
| 3 | React + Vite + API client | DJ 3.4 `2-react-vite-integration` | Trim, then extend | Existing lesson is thin. Add: router, auth state, API client wrapper, protected routes, `.env` handling, dev proxy to Django. **Drafted.** Replaces the source's CORS approach with a Vite proxy to match the one-origin NGINX deployment. |
| 4 | Background tasks with Celery + Redis | DJ `_cloud-track/celery` | Copy | Reframe around a task triggered by a domain event (email is the demo, but import, report or image processing are equally valid). |
| 5 | Caching a read-heavy endpoint | DJ 2.1 `10-caching-strategies` | Trim | Cache one read-heavy endpoint and invalidate it on change. Dashboard is the demo only. **Drafted.** The source stops at local memory and defers Redis here, so this lesson adds the Redis backend, key scoping, `on_commit` invalidation and fail-open behaviour. |
| 6 | Milestone 1 challenge | brief | New | Required capabilities 1–8 working locally, checked against the learner's proposal. |

## 5.2 Containerise and deploy

All seven drafted. Files are in `content/5.2-containerise-and-deploy/`.

| # | Lesson | Source | Action | Notes |
|---|---|---|---|---|
| 1 | Where should your project run? (decision record #2) | CC 1.2 | Trim | The capstone fixes one VPS and Compose. The lesson asks learners to justify that for their project, size it by counting processes, and estimate cost with dated prices. Introduces the decision-record template (`brief/decision-record-template.md`, same fields as the CC course). |
| 2 | Dockerising Django and building React | DJ `_cloud-track/docker-and-cicd` 1–2, CC 2.2 | Merge | Backend image plus a three-target multi-stage frontend image (`build`, `web-local`, `web-prod`). WhiteNoise serves Django static files so NGINX needs no shared volume. |
| 3 | Docker Compose: the full stack | DJ `3-docker-compose`, CC 2.3 | Merge | Three-file layering: `compose.yaml` (shared), `compose.override.yaml` (dev, auto-loaded), `compose.prod.yaml` (server). Health-gated start order, service-name networking, volumes. |
| 4 | Production database and object storage (records #3, #4) | CC 1.3, 1.4 | Trim | RPO/RTO, `pg_dump` backups copied off-server, restore drill, private bucket, least privilege, signed URLs, the `FILE_STORAGE` guard. |
| 5 | The server, SSH and the firewall | CC 2.1 | Trim | Provider-agnostic. Deploy user, SSH hardening, two firewalls, the Docker-bypasses-ufw trap, Docker install, read-only deploy key. |
| 6 | Domain, DNS, NGINX and HTTPS | CC 2.4, 2.5 | Merge | Cloudflare DNS (proxy off first), production NGINX, staging-then-real Let's Encrypt via `jonasal/nginx-certbot`, Django behind a proxy, `COMPOSE_FILE` to select the prod stack. |
| 7 | Milestone 2 challenge | brief | New | Live URL; files in object storage. Self-check against the M2 rubric. |

## 5.3 Automate and present

| # | Lesson | Source | Action | Notes |
|---|---|---|---|---|
| 1 | CI/CD with GitHub Actions | DJ `_cloud-track/docker-and-cicd/4-cicd-pipeline`, CC 3.1 | Merge | Test, build, push image, deploy over SSH, verify with `/api/health/`. Same for every project. Drafted. |
| 2 | Rollback and failed releases | CC 3.1 | Trim | Drafted. Auto rollback, rollback workflow, expand/contract, runbook, two drills. |
| 3 | Observability and scaling basics | CC 4.1–4.3 | Trim heavily | Logs, health checks, one bottleneck and one fix. Produces record #5. Drafted. |
| 4 | Defending an architecture | CC 3.3, 4.6 | Trim | Diagram and trade-offs. Drafted, plus `brief/defence-template.md`. |
| 5 | Debugging production | DJ 5.7 `1-debugging`, `2-debugging` | Trim | Optional: reading container logs and common failures. Drafted (path-walk method and a five-fault lab). |
| 6 | Demo day and defence | brief | New | Each learner demos one flow for each of two roles and defends their own architecture. Drafted. |

## Gaps filled inside the 5.1 lessons
These were required by the Milestone 1 rubric but had no lesson of their own, so they live inside existing ones:
- **Postgres and Redis locally** (a `compose.yaml` with only those two services, Django and Vite on the host): lesson 1. Week 2 extends the same file.
- **Env-driven settings, `.env.example`, secrets hygiene:** lesson 1.
- **File upload validation and the dev/S3 storage switch:** lesson 2, section 8. Week 2 lesson 4 wires the real bucket.

## Week 2 design decisions
- **Static files:** WhiteNoise inside Django, not a shared volume with NGINX. One fewer moving part, and admin CSS just works.
- **Migrations** run in the backend's start command, not the image entrypoint, so the worker (same image) never migrates. Races between several backend replicas are noted as a known limit. Week 3 returns to this.
- **Selecting the prod stack on the server:** `COMPOSE_FILE` in the server's `.env`, so plain `docker compose` can't pick up the dev override by accident.
- **Cost:** no prices anywhere. Learners copy dated prices from provider pages, as in the CC course.

## Week 2 not verified
Docker's daemon was not running when this was drafted, so these have **not** been run end to end and need a real pass on a spare server and domain before the cohort uses them:
- Image builds (`backend`, and the `build`, `web-local`, `web-prod` frontend targets)
- The NGINX configs (checked only for brace balance, not with `nginx -t`)
- The `jonasal/nginx-certbot` behaviour: cert name from the path, the staging-to-production switch (lesson 6 tells learners to remove the `letsencrypt` volume), and whether its bundled port-80 server coexists with our config
- Server steps in lessons 5 and 6 (SSH drop-in precedence, ufw, Docker install, deploy key)
- `scripts/backup.sh` (syntax-checked only) and the restore drill

What *was* verified: all three Compose layering modes with `docker compose config`, the required-variable guard, `django-storages` option names and signed-URL output against django-storages 1.14.6, and Python syntax of every code block.

## Week 3 design decisions
- **Registry:** GHCR with the job's `GITHUB_TOKEN`, not Docker Hub. No extra account or long-lived registry secret.
- **Deploy logic lives in `scripts/deploy.sh` on the server**, called over SSH, so it is versioned, testable and usable by hand. Workflows stay thin.
- **Version-aware health check:** `/api/health/` reports `version` (the commit SHA via `APP_VERSION`), because an old container also answers 200. Week 1's health view is extended in week 3 lesson 1, not edited in week 1.
- **Prod Compose runs images only** (`build: !reset null`), `IMAGE_TAG` defaults to `unset` so read-only compose commands work without a tag.
- **Rollback** is the same `release` function with the previous SHA. Recreate strategy, so there is downtime; the lessons say so and ask learners to defend it.
- **CI-only SSH key**, environment secrets, per-job `permissions`, inputs through `env:` to avoid script injection.

## Week 3 not verified
- The workflows have been linted with `actionlint` but **never run on GitHub**. Action major versions were checked with `gh api` on the drafting date and will drift.
- `scripts/deploy.sh` was tested against stubbed `docker`/`git`/`curl` (10 scenarios, all passing), not against a real server, registry or SSH session.
- GHCR login from the server, the SSH key and known_hosts flow, and GitHub plan limits on branch protection and required reviewers.
- The k6 load script, `gunicorn.conf.py` on Linux, and the NGINX `X-Request-ID` / `log_format` additions (`nginx -t` not run).
- `docker compose config` was run on the images-only `compose.prod.yaml`; the `x-logging` version was checked earlier in the scratch copy.
- The request-ID middleware and `LOGGING` config were run through Django's real test client and work.

## Stretch modules (optional)
- Live updates: from DJ 5.4 `1-django-channels-websockets`.

## Deliberately dropped
Serverless in depth (CC 3.2), most of 4.x system-design theory, CC take-homes and hands-on exercises 2.6 and 4.8, AWS Elastic Beanstalk, Render deployment (DJ 4.4 lesson 6). RAG and AI features belong to the Django course, not the capstone.

## Open items
- The React lesson source is DJ 3.4 (`2-react-vite-integration`), not 5.5 as first noted. It uses CORS and WhiteNoise, which the capstone deliberately doesn't.
- Check DJ 4.4's Render lesson and the CC course's lms/ layout for conventions to match.
- Decide whether rubrics follow the DJ one-file-per-challenge layout or one per milestone (proposed: one per milestone, plus a final defence rubric). Rubrics must score against the required-capabilities list, not domain features, so they work for any project.
- Instructor capacity: proposals need a quick approval turnaround in the first days. Consider a proposal review slot on day 1 and a shortlist of pre-approved ideas for learners who are stuck.
- Peer risk: with different projects, learners can't debug each other's domain logic as easily. Plan shared-technique help channels (Celery, Docker, NGINX) rather than per-project ones.
