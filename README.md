# Capstone: Ship a Full-Stack Django + React Product

Official curriculum for the capstone module in the Software Engineering Program.

- **Course description:** A three-week capstone. Each learner picks their own project and builds it from scratch: a React (Vite) frontend and a Django REST backend, containerised with Docker Compose and served from a single domain by NGINX on a VPS. The technical requirements are the same for everyone, so any project that exercises them fits. Weeks combine the advanced Django topics (background tasks, caching, React integration) with the cloud skills of hosting decisions, containers, domains, HTTPS, CI/CD and observability.
- **Course objective:** Learners can design, build, deploy and defend a production-style full-stack application of their own choosing, and justify each infrastructure choice with their project's requirements and cost.
- **Skills:** Django REST Framework, React + Vite, Celery, Redis, PostgreSQL, Docker, Docker Compose, NGINX, Let's Encrypt, S3 or R2, GitHub Actions, health checks and logging.
- **Prerequisites:** Django course weeks 1–4 (ORM, auth and RBAC, DRF, testing), basic React, Git and GitHub, and the command line.
- **Before week 1:** accounts for GitHub (images are stored in its registry, GHCR), AWS (MFA and billing alert) and Cloudflare; a registrar account and budget for a cheap domain; a VPS provider confirmed with costs communicated up front; Docker, Git and Node installed.

The capstone brief and required capabilities are in [`brief/capstone-brief.md`](brief/capstone-brief.md), and the proposal form is [`brief/proposal-template.md`](brief/proposal-template.md). The lesson-by-lesson source map is in [`PLAN.md`](PLAN.md).

## How the module works
Week 1 starts with a project proposal that the instructor approves. Lessons are short and teach each technique once. Most of each week is build time on your own project. Lessons use a small running example (a support ticketing app) only to show the technique, and every milestone is checked against your proposal and the required-capabilities list.

## Curriculum

### Week 1 (5.1): Build and integrate
> **Objective:** Have the whole product working locally: a Django API with role-based permissions, a React frontend that talks to it, asynchronous email through Celery and Redis, and a cached dashboard.
- Planning your project: proposal, user stories, data model, API contract
- Django API checkpoint: roles and permissions
- React + Vite + API client: routing, auth state, protected routes, environment config
- Background tasks with Celery and Redis
- Caching the dashboard
- **Milestone 1:** required capabilities 1–8 working locally with tests

### Week 2 (5.2): Containerise and deploy
> **Objective:** Put your project on the public internet over HTTPS, with every component running in containers and every infrastructure choice justified.
- Where should your project run? Hosting decision and cost drivers
- Dockerising Django and building React in a multi-stage image
- Docker Compose: nginx, backend, Postgres, Redis, worker
- Managed Postgres and object storage
- VPS, SSH and firewall
- Domain, DNS, NGINX (static React, API proxy, SPA fallback) and HTTPS
- **Milestone 2:** live URL, files in object storage

### Week 3 (5.3): Automate and present
> **Objective:** Make deployments repeatable and recoverable, observe the running system, and defend the architecture.
- CI/CD with GitHub Actions: test, build, deploy, verify
- Rollback and failed releases
- Observability and scaling basics
- Defending an architecture
- Debugging production (optional)
- **Milestone 3:** pipeline with rollback, decision records, demo and architecture defence

### Stretch (optional)
Live updates with WebSockets.

## Repository layout
```
brief/      capstone brief, proposal template, decision record template
content/    lessons per week
rubrics/    milestone and defence rubrics
PLAN.md     lesson map and sources
```
