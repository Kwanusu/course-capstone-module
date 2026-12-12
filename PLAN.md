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

| # | Lesson | Source | Action | Notes |
|---|---|---|---|---|
| 1 | Where should your project run? (decision record) | CC 1.2 | Trim | VPS vs managed vs serverless, and cost drivers, judged against the learner's own traffic and needs. Produces decision record #2. |
| 2 | Dockerising Django and building the React app | DJ `_cloud-track/docker-and-cicd` 1–2, CC 2.2 | Merge | Multi-stage build: Node builds React, NGINX serves it. |
| 3 | Compose: nginx, backend, postgres, redis, worker | DJ `3-docker-compose`, CC 2.3 | Merge | Volumes, env files, service names. |
| 4 | Managed Postgres and object storage | CC 1.3, 1.4 | Trim | RDS or container with backups; S3/R2 via `django-storages`. Produces records #3 and #4. |
| 5 | VPS, SSH, firewall | CC 2.1 | Trim | |
| 6 | Domain, DNS, NGINX and HTTPS | CC 2.4, 2.5 | Merge | NGINX config: static React, `/api` proxy, SPA fallback. Let's Encrypt. Cloudflare DNS. |
| 7 | Milestone 2 challenge | brief | New | Live URL; files in object storage. |

## 5.3 Automate and present

| # | Lesson | Source | Action | Notes |
|---|---|---|---|---|
| 1 | CI/CD with GitHub Actions | DJ `_cloud-track/docker-and-cicd/4-cicd-pipeline`, CC 3.1 | Merge | Test, build, push image, deploy over SSH, verify with `/api/health/`. Same for every project. |
| 2 | Rollback and failed releases | CC 3.1 | Trim | |
| 3 | Observability and scaling basics | CC 4.1–4.3 | Trim heavily | Logs, health checks, one bottleneck and one fix. Produces record #5. |
| 4 | Defending an architecture | CC 3.3, 4.6 | Trim | Diagram and trade-offs. |
| 5 | Debugging production | DJ 5.7 `1-debugging`, `2-debugging` | Trim | Optional: reading container logs and common failures. |
| 6 | Demo day and defence | brief | New | Each learner demos one flow for each of two roles and defends their own architecture. |

## Gaps filled inside the 5.1 lessons
These were required by the Milestone 1 rubric but had no lesson of their own, so they live inside existing ones:
- **Postgres and Redis locally** (a `compose.yaml` with only those two services, Django and Vite on the host): lesson 1. Week 2 extends the same file.
- **Env-driven settings, `.env.example`, secrets hygiene:** lesson 1.
- **File upload validation and the dev/S3 storage switch:** lesson 2, section 8. Week 2 lesson 4 wires the real bucket.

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
