# Capstone Brief: Your Own Product

Each learner picks their own project and builds it from scratch over three weeks: a React frontend and a Django REST backend, served from one domain on a VPS behind NGINX.

The project is yours. The **technical requirements below are the same for everyone**, and that is what you are graded on. A good project is one that exercises every requirement naturally, so choose with that in mind.

## Step 0: Pick and propose your project (before building)

Submit a one-page proposal (see [`proposal-template.md`](proposal-template.md)) and get it approved by your instructor before you start building. Approval checks scope and fit, not whether the idea is good.

The proposal names:
- The problem and who the users are.
- At least two roles and what each can do.
- Your core domain models and the one workflow that makes the product interesting.
- Where each of the required capabilities below shows up in your project.
- What you will cut first if you fall behind.

### What makes a good project
- **Fits three weeks.** If you can't describe the whole thing in a few sentences, it is too big. Cut features, not requirements.
- **Has real roles.** Different users see and do different things, and the API enforces it.
- **Has a workflow.** Records move through states or steps (a ticket is resolved, an order is shipped, a booking is confirmed).
- **Needs files and background work.** Something users upload or something the system generates, and something slow or external that shouldn't block a request.
- **Is yours to explain.** You will defend every choice at the end.

### Not allowed as your capstone
- A tutorial or course project you have already built.
- A project whose main value is an AI or ML feature. Those belong to the Django course, and the capstone is graded on the engineering around the app.
- Anything that handles real payments, real medical or personal data, or needs third-party approval to run.

### Example projects
Use these for inspiration, or as a size check. Any of them meets the requirements.

| Project | Roles | Workflow | Async work | Files |
|---|---|---|---|---|
| Support ticketing | customer, agent, admin | ticket status | email on reply | attachments |
| Event booking | organiser, attendee | draft → published → sold out | confirmation email, reminders | event images |
| Clinic appointments | patient, practitioner, admin | requested → confirmed → done | reminder emails | referral documents |
| Freelance job board | client, freelancer | posted → hired → delivered | match notifications | portfolio files, deliverables |
| Course or cohort tracker | instructor, student | submitted → reviewed → graded | feedback emails, report export | submissions |
| Inventory and orders | shop owner, staff | order placed → packed → shipped | low-stock alerts, CSV import | product photos |
| Community issue reporter | resident, moderator | reported → triaged → fixed | status emails | photos |

## Required capabilities (the same for every project)

Each one is checked against your own domain. The proposal says where it lives.

1. **Authentication.** Users can register and log in (token or session auth, justified in a decision record).
2. **Roles and permissions.** At least two roles with different access. Role checks are enforced in the API. Hiding a button in React doesn't count. Users can only see and change what their role allows, including ownership rules (for example, you only see your own records).
3. **A real domain.** At least three related models, full CRUD through DRF, and at least one workflow with states or steps that only certain roles can move.
4. **File handling.** Users upload or the system generates files. They are stored in object storage (S3 or R2) in production and local storage in development, switched by configuration.
5. **Asynchronous work.** At least one task runs in Celery with Redis as the broker, triggered by something that happens in your domain (email, report, import, image processing). The API request must not wait for it.
6. **Caching.** At least one read-heavy endpoint is cached, and the cache is invalidated when the underlying data changes. Examples: a dashboard, a summary, a public listing.
7. **A React app** with login, a list view with filters, a detail view, a create or edit form, and at least one view specific to a non-default role. Protected routes follow your roles.
8. **A health endpoint** at `/api/health/` that checks the database and Redis. Used by the deploy and monitoring.

You may add any endpoints and features you like. You may not drop a requirement. If one doesn't fit your idea, change the idea or talk to your instructor, since a requirement can't be swapped for another.

## Stretch features (optional, not graded for the pass mark)
- **Live updates:** WebSocket notification when a record changes.
- Anything else your project would benefit from. Agree it with your instructor first.

## Engineering requirements
- Postgres as the database. Redis for the cache and Celery broker.
- Tests: models, permissions (each role against each endpoint) and the Celery task, with coverage reported.
- Everything runs with `docker compose up` locally and in production, with separate settings.
- No secrets in git. Configuration comes from environment variables.

## Deployment requirements
- One public domain over HTTPS (Let's Encrypt).
- NGINX serves the built React app at `/` (with a fallback to `index.html` for client-side routes) and proxies `/api/` and `/admin/` to Django.
- Production uses managed Postgres or a Postgres container with a documented backup approach, and S3 or R2 for files. The choice is justified in a decision record.
- A GitHub Actions pipeline runs tests, builds images and deploys on merge to `main`, with a documented rollback.

## Deliverables
1. Approved project proposal.
2. Public URL and repository.
3. `README.md` with what the product does, setup, architecture diagram and environment variable reference.
4. Decision records for: auth approach, compute/hosting, database hosting, file storage, and one scaling or caching choice. Each names the alternatives and the cost, and is judged against **your project's** needs and traffic. Use [`decision-record-template.md`](decision-record-template.md).
5. A short recorded or live demo covering one flow for each of two different roles.
6. A written defence of the architecture (see [`rubrics/final-defence.md`](../rubrics/final-defence.md)).

## Weekly milestones
| Week | Milestone |
|---|---|
| Start of 5.1 | Proposal approved |
| 5.1 | Capabilities 1–8 working locally with tests; Celery task and caching in place |
| 5.2 | Full stack in Compose; live on the domain with HTTPS; files in object storage |
| 5.3 | CI/CD with rollback; health checks and logging; decision records; demo and defence |

Milestones are checked against your proposal and the required-capabilities list, not against a shared feature list.
