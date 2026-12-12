# Milestone 3: Automate and operate (week 5.3)

**Goal:** deployments are repeatable and recoverable, the running system can be observed, and the decisions are written down.
**Check against:** the deployment requirements and decision-record deliverables in the brief. The architecture defence is scored separately in [`final-defence.md`](final-defence.md).

★ = must be **Meets** to pass.

| # | Criterion | Not yet | Meets (evidence) | Exceeds |
|---|---|---|---|---|
| 1 ★ | **CI pipeline** | No pipeline, or it doesn't run tests. | A GitHub Actions workflow runs the tests on every pull request, and a failing test blocks the merge (branch protection or equivalent). | Linting, coverage threshold, and dependency caching. |
| 2 ★ | **Automated deploy** | Deploys are manual. | A merge to `main` builds and pushes images, deploys to the server (for example over SSH), then verifies `/api/health/` before the run is marked successful. Shown by a live merge. | Zero or near-zero downtime during a deploy. |
| 3 ★ | **Secrets in the pipeline** | Credentials in the workflow file. | Server and registry credentials are stored as GitHub secrets. Nothing sensitive appears in workflow logs. | Deploy credentials are scoped to the minimum needed. |
| 4 ★ | **Rollback** | No documented rollback, or it was never tried. | A rollback procedure is documented **and demonstrated**: a bad release is deployed on purpose, detected by the health check, and the previous version is restored. Images are tagged so earlier versions can be redeployed. | Rollback is automatic when the health check fails after deploy. |
| 5 ★ | **Migrations and releases** | A deploy can break the database or leave it half-migrated. | The learner can explain and show how migrations run during a deploy, and how a failed migration is handled. | Backwards-compatible migration pattern demonstrated. |
| 6 ★ | **Observability** | Logs can't be found, or errors are invisible. | Logs from every service are reachable (`docker compose logs`, or shipped). A health check is used for monitoring (an uptime monitor or similar) and the learner can show it detecting a deliberate failure. Logs use useful levels and include enough context to trace a request. | Structured logs, or an error-tracking tool, or an alert that notifies the learner. |
| 7 ★ | **Scaling or caching decision (record #5)** | No evidence of a bottleneck. | One real bottleneck is **measured** (a slow endpoint, query count, load test, or cache hit rate), one fix is applied, and the result is measured again. Written up as decision record #5 with alternatives and cost. | The fix is chosen from several measured options. |
| 8 ★ | **Decision records 1–5 complete** | Any record missing. | All five records exist: auth, compute/hosting, database hosting, file storage, scaling or caching. Each names the problem, the alternatives, the cost and the reason, and is judged against **this project**. Records 2–4 are updated if anything changed since milestone 2. | Records state when they would be revisited (the trigger). |
| 9 ★ | **README** | Missing or can't be followed. | `README.md` covers what the product does, local setup, an architecture diagram, an environment variable reference, deploy and rollback steps. A classmate or instructor can follow the setup from the README alone. | Includes a runbook for common failures. |
| 10 | **Debugging production** (optional) | | The learner can find a failure from container logs and explain the cause. | |

## Result
- ☐ Pass (all ★ Meets) ☐ Resubmit by: ______
- Exceeds count: ____
- Notes per criterion:
