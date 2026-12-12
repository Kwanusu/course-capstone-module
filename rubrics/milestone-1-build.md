# Milestone 1: Build and integrate (week 5.1)

**Goal:** the whole product works locally: API, React app, async work, caching, and tests.
**Check against:** the learner's approved proposal and capabilities 1–8 in the brief. Run from a fresh clone with `docker compose up` (or the documented local setup).

★ = must be **Meets** to pass.

| # | Criterion | Not yet | Meets (evidence) | Exceeds |
|---|---|---|---|---|
| 1 ★ | **Proposal alignment** | Built something that differs from the approved proposal, without agreement. | The built product matches the proposal, or deviations were agreed and noted in the README. | Scope was actively managed (something cut or added with reasons). |
| 2 ★ | **Authentication** | No working register or login. | Register and login work. Protected endpoints reject unauthenticated calls with 401. Auth approach is noted for decision record #1. | Handles token expiry or refresh, or logout, cleanly in React. |
| 3 ★ | **Roles and permissions** | A role can reach data or actions it shouldn't, in the API. | At least two roles with different access. Ownership rules hold (users can't read or edit others' records). Checked by calling the API directly, not through the UI. | Object-level permissions are reusable (permission classes), not repeated in each view. |
| 4 ★ | **Domain model and workflow** | Fewer than three related models, or no workflow. | At least three related models with sensible relations and constraints. CRUD works through DRF. One workflow with states or steps, where only permitted roles can move it and invalid transitions are rejected. | Transitions are modelled explicitly (state-transition logic in one place, history recorded). |
| 5 ★ | **File handling (dev)** | Files can't be uploaded or served. | Upload works through the API with validation (type and size). Storage is chosen by configuration, with local storage in dev and the S3/R2 backend ready for prod. | Presigned URLs, or generated files (reports, exports) as well as uploads. |
| 6 ★ | **Asynchronous work** | Work runs inside the request, or the task never runs. | A Celery task is triggered by a domain event, with Redis as broker. The API response returns without waiting for it. Demonstrated by showing the worker log and response timing. Failure doesn't break the request. | Retries with backoff, or the task is idempotent and shown to be. |
| 7 ★ | **Caching** | No caching, or stale data is served after a change. | A read-heavy endpoint is cached in Redis. A write that changes the data visibly invalidates the cache (shown before/after). | Cache keys are scoped by role or user where needed. Hit rate or timing is measured. |
| 8 ★ | **React app** | Missing a required view, or routes aren't protected. | Login, list with filters, detail, create/edit form, and a view specific to a non-default role. Routes are protected by role. API base URL comes from environment config. | Loading, empty and error states are handled throughout. |
| 9 ★ | **Health endpoint** | Missing, or always returns OK. | `/api/health/` checks the database and Redis, and returns a non-200 if either is down (shown by stopping one). | |
| 10 ★ | **Tests** | Tests missing or failing. | Tests pass in a clean environment. They cover models, **each role against each endpoint** (including denied cases), and the Celery task. Coverage is reported. | Coverage target set and met, with tests for the cache invalidation. |
| 11 ★ | **Config and secrets** | Secrets in git, or settings hard-coded. | All configuration comes from environment variables. `.env.example` exists with no real values. A secrets scan of the repo history shows nothing. Settings separate dev and prod. | |
| 12 | **Code quality and Git** | One large commit, or no README. | Readable commit history on feature branches or small commits. README gives local setup that works as written. | Meaningful PRs with review notes. |

## Result
- ☐ Pass (all ★ Meets) ☐ Resubmit by: ______
- Exceeds count: ____
- Notes per criterion:
