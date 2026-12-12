# Milestone 2: Containerise and deploy (week 5.2)

**Goal:** the project is live on the public internet over HTTPS, every component runs in containers, and the infrastructure choices are justified.
**Check against:** the deployment requirements in the brief and the learner's own project needs.

★ = must be **Meets** to pass.

| # | Criterion | Not yet | Meets (evidence) | Exceeds |
|---|---|---|---|---|
| 1 ★ | **Container images** | Images don't build, or secrets are baked in. | Backend image builds. The React app is built in a multi-stage image (Node builds, NGINX serves). No secrets in any image layer. `.dockerignore` is present. | Small final images, non-root user, pinned base versions. |
| 2 ★ | **Compose stack** | Services need manual steps to start. | `docker compose up` starts nginx, backend, Postgres, Redis and worker from a clean clone. Service names, volumes and env files are used correctly, and data survives a restart. Dev and prod use separate settings. | Healthchecks and `depends_on` conditions so start order is reliable. |
| 3 ★ | **Live on HTTPS** | Not reachable, or on plain HTTP. | The public URL loads over HTTPS with a valid Let's Encrypt certificate. HTTP redirects to HTTPS. DNS is configured through the learner's own domain. | Automatic certificate renewal shown to work. |
| 4 ★ | **NGINX behaviour** | Client-side routes 404 on refresh, or the API is unreachable. | NGINX serves the built React app at `/`. Refreshing a deep client-side route works (fallback to `index.html`). `/api/` and `/admin/` proxy to Django. Static files and uploads are served correctly. | Caching headers and gzip for static assets. |
| 5 ★ | **Roles work in production** | A role-based flow fails live. | A fresh account for each of two roles is exercised live: register or log in, then do each role's main action. | |
| 6 ★ | **Object storage** | Files stored on the container disk in production. | In production, files go to S3 or R2 through configuration only (no code change from dev). An uploaded file appears in the bucket. Access is scoped (least-privilege credentials, no public write). | Presigned URLs, or lifecycle rules. |
| 7 ★ | **Database in production** | The database lives only in an unbacked-up container. | Managed Postgres, or a container with a documented backup **and a restore that was actually tested**. Not exposed to the public internet. | Automated scheduled backups with retention. |
| 8 ★ | **Server hardening** | Root login with password, or all ports open. | SSH uses keys with password login disabled. Firewall allows only needed ports (22, 80, 443). Non-root deploy user. | fail2ban or equivalent. Unattended security updates on. |
| 9 ★ | **Async work in production** | Worker isn't running or emails/tasks silently fail. | The Celery worker runs in the stack. The learner triggers the task from the live site and shows the result. | Worker restart policy is set and demonstrated. |
| 10 ★ | **Decision records 2–4** | Missing, or a single option with no reasoning. | Records for compute/hosting, database hosting, and file storage. Each names at least two alternatives, the cost (monthly, with assumptions) and why the choice fits **this project's** needs. | Includes the trigger that would make them change the decision. |
| 11 | **Secrets in production** | Secrets in the repo or visible in logs. | Secrets live in server-side env files or a secrets manager, never in git. Debug mode is off. `ALLOWED_HOSTS` and CORS are set to the real domain. | |

## Result
- ☐ Pass (all ★ Meets) ☐ Resubmit by: ______
- Exceeds count: ____
- Live URL checked on (date): ______
- Notes per criterion:
