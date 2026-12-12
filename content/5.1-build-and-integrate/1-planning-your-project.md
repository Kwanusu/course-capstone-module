---
title: Planning Your Project
---

# Planning Your Project

You have three weeks and one project. The most common reason a capstone fails is not a hard technical problem. It is a plan that was too big, or too vague, to finish. This lesson is short on purpose: you leave it with an approved plan and a running skeleton, and then you build.

By the end you will have:

1. A **proposal** approved by your instructor (`brief/proposal-template.md`).
2. A **permission matrix**: who can do what.
3. An **ERD**: your models and how they relate.
4. An **endpoint list**: your API contract.
5. A **repository skeleton** with Postgres and Redis running locally.

## Throughout the module

Examples use a small **ticketing app** (customers open tickets, agents reply). It is only a vehicle for showing each technique. Every lesson ends with an **Apply to your project** checklist, and that is where your own domain goes. If an example doesn't match your project, translate it: a ticket might be your booking, order, job, or submission.

## 1. Sizing your project

A project that fits has these shapes:

| Fits in three weeks | Too big |
|---|---|
| 3–5 models | 10+ models |
| 6–10 user stories | "And also a mobile app, payments, and a recommendation engine" |
| One workflow that matters | Several complicated workflows |
| Roles differ in 2–3 clear ways | Fine-grained, per-field permissions for five roles |

Two quick tests:

- **The one-minute test.** Can you explain what it does, for whom, and why in one minute? If not, cut.
- **The demo test.** Can you demo the whole thing in five minutes, with two different roles? If not, cut.

Remember that the **infrastructure work is the same size for every project**. Deploying, CI/CD and observability take a fixed amount of your three weeks, however simple your domain is. Keep the domain small and finish it well.

## 2. From idea to user stories

A user story is one sentence: **As a `<role>`, I can `<do something>`, so that `<reason>`.**

For the ticketing example:

1. As a customer, I can open a ticket with a title, description and priority, so that I can get help.
2. As a customer, I can see only my own tickets, so that my issues stay private.
3. As an agent, I can see all tickets and assign one to myself, so that work is shared out.
4. As an agent, I can reply to a ticket and change its status, so that the customer is helped.
5. As a customer, I receive an email when an agent replies, so that I don't have to keep checking.
6. As an agent, I can see how many tickets are in each status, so that I know where the backlog is.

Notice how the stories line up with the eight required capabilities in the brief. Story 5 is the async task. Story 6 is the cached endpoint. Story 2 is the ownership rule.

**Write yours (6–10 stories), then map each required capability to at least one of them.** If a capability has no story, your project can't meet it yet, and now is the time to change the idea, not in week 3.

## 3. The permission matrix

Write down every role against every action before you write any code. Blank cells are where security bugs come from.

| Action | Anonymous | Customer (owner) | Customer (other) | Agent | Admin |
|---|:--:|:--:|:--:|:--:|:--:|
| Register / log in | yes | yes | yes | yes | yes |
| List tickets | no | own only | own only | all | all |
| Create ticket | no | yes | yes | yes | yes |
| View ticket | no | yes | **no** | yes | yes |
| Change status / assignee | no | no | no | yes | yes |
| Reply | no | yes | **no** | yes | yes |
| Delete ticket | no | no | no | no | yes |
| Manage users | no | no | no | no | yes |

The bold cells are the ones that matter most. They are the "someone else's data" cases, and they will be the hardest ones to get right. Later you will turn this table directly into tests (lesson 2).

## 4. The ERD

Sketch your models, their fields and the relations. Plain text is fine:

```
User ──< Ticket >── User (assignee, nullable)
  │         │
  │         └──< Reply
  │         └──< Attachment
  └ role: customer | agent | admin

Ticket: id, title, description, priority, status, customer(FK), assignee(FK null),
        created_at, updated_at
Reply:  id, ticket(FK), author(FK), body, notified_at(null), created_at
Attachment: id, ticket(FK), file, uploaded_by(FK), created_at
```

Check yours against these questions:
- Does every model have a clear owner (a user it belongs to)?
- Where is your **workflow state** stored, and what are the allowed transitions?
- Which fields are set by the system and never by the client (owner, timestamps, status transitions)?
- Where do uploaded files attach?
- What is the "slow thing" that your async task will do?

## 5. The endpoint list

Turn the stories into endpoints. A table is enough:

| Method | Path | Who | Notes |
|---|---|---|---|
| POST | `/api/auth/register/` | anyone | Role is always set by the server |
| POST | `/api/auth/login/` | anyone | Returns a token |
| GET | `/api/auth/me/` | logged in | Returns the user **and their role**, which the React app needs |
| GET, POST | `/api/tickets/` | by role | Customers see only their own. `?status=` filter |
| GET, PATCH | `/api/tickets/{id}/` | by role | PATCH is staff only |
| GET, POST | `/api/tickets/{id}/replies/` | by role | Triggers the email task |
| POST | `/api/tickets/{id}/attachments/` | by role | Validated upload |
| GET | `/api/dashboard/stats/` | staff | Cached |
| GET | `/api/health/` | anyone | Checks DB and Redis |

Mistakes that cost time later:
- **Forgetting `/auth/me/`.** React needs to know the current user's role. Without this endpoint the frontend ends up guessing.
- **Letting the client send the owner.** The owner is `request.user`, never a field in the request body.
- **Using verbs in paths** (`/api/closeTicket/`). Use `PATCH /tickets/{id}/` with a status, and validate the transition.

## 6. Finalise and get approved

Update your proposal with the stories, matrix, ERD and endpoint list. Submit it for approval before you build. The instructor checks three things: all eight capabilities are covered, it fits three weeks, and it isn't on the disallowed list. Approval is about scope, not about whether the idea is clever.

Write your **cut list** too: the three features you'd drop first if you fall behind. Decide now, calmly, rather than on day 5 at midnight.

## 7. Repository skeleton

One repository, two apps and a shared compose file for the backing services:

```
my-project/
├── backend/            Django project (config/) and apps
├── frontend/           Vite + React
├── compose.yaml        Postgres and Redis for local development
├── .env.example        Every variable, with no real values
├── .gitignore
└── README.md
```

### Create the Django project

```bash
mkdir my-project && cd my-project
git init
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install django djangorestframework "psycopg[binary]" celery redis python-dotenv
django-admin startproject config backend
```

Pin your dependencies in `backend/requirements.txt` (`pip freeze` is a start, but trim it to the packages you chose).

### Postgres and Redis with Docker

You don't install Postgres or Redis on your machine. Run them in containers and run Django and Vite directly on your machine while you develop.

```yaml
# compose.yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

```bash
# .env.example  (copy to .env and fill in; .env is never committed)
DJANGO_SECRET_KEY=change-me
DJANGO_DEBUG=1
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

POSTGRES_DB=app
POSTGRES_USER=app
POSTGRES_PASSWORD=change-me
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

CELERY_BROKER_URL=redis://localhost:6379/0
CACHE_URL=redis://localhost:6379/1
```

```bash
cp .env.example .env     # edit the values
docker compose up -d     # starts db and redis in the background
docker compose ps        # both should be "running"
```

Week 2 extends this same file with the backend, worker and NGINX services, so keep it tidy.

### Settings that read the environment

```python
# backend/config/settings.py (the parts that matter now)
import os
from pathlib import Path
from dotenv import load_dotenv

BASE_DIR = Path(__file__).resolve().parent.parent
load_dotenv(BASE_DIR.parent / ".env")

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]          # no default: fail loudly if missing
DEBUG = os.environ.get("DJANGO_DEBUG", "0") == "1"    # off unless asked for
ALLOWED_HOSTS = os.environ.get("DJANGO_ALLOWED_HOSTS", "").split(",")

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ["POSTGRES_DB"],
        "USER": os.environ["POSTGRES_USER"],
        "PASSWORD": os.environ["POSTGRES_PASSWORD"],
        "HOST": os.environ.get("POSTGRES_HOST", "localhost"),
        "PORT": os.environ.get("POSTGRES_PORT", "5432"),
    }
}
```

Two habits to start on day one:
- **`SECRET_KEY` has no default.** A hard-coded fallback ends up in production.
- **`DEBUG` is off unless you turn it on.** The safe value is the one you get by forgetting.

You need separate dev and production settings by the end of week 2 (the milestone 1 rubric already checks that they're separate). The simplest approach is to keep one `settings.py` driven by environment variables, as above, and to avoid anything that differs between environments being hard-coded.

Check that it all works:

```bash
cd backend
python manage.py migrate
python manage.py runserver
```

Before you commit, confirm that `.env` is ignored and that no secret is in the repo:

```bash
git status            # .env must not appear
git check-ignore .env # should print ".env"
```

```gitignore
# .gitignore (start)
.env
.venv/
__pycache__/
*.pyc
node_modules/
frontend/dist/
backend/media/
.coverage
htmlcov/
```

## 8. A suggested plan for the week

| Day | Focus |
|---|---|
| 1 | This lesson: proposal approved, skeleton running |
| 2 | Models, auth, roles and permissions, with tests (lesson 2) |
| 3 | Workflow, attachments, the rest of the API; start React (lesson 3) |
| 4 | React views; Celery task (lessons 3 and 4) |
| 5 | Caching, tests, README, polish, milestone check (lessons 5 and 6) |

Treat this as a guide. If you are behind by the end of day 3, use your cut list.

## Apply to your project

- [ ] 6–10 user stories written, each capability from the brief covered by at least one
- [ ] Permission matrix complete, with no blank cells
- [ ] ERD drawn, with the workflow states and the owner of every model marked
- [ ] Endpoint list written, including `/api/auth/me/` and `/api/health/`
- [ ] Cut list: three things you'd drop first
- [ ] Proposal submitted and approved
- [ ] Repository created, `.env` ignored, `.env.example` committed
- [ ] `docker compose up -d` starts Postgres and Redis, and `migrate` succeeds

## Key Takeaways

- **A small project, finished well,** beats a big one that isn't. The infrastructure work is the same size for every project.
- **Map every required capability to a story** before you start building.
- **Write the permission matrix first.** It becomes your tests.
- **The server decides** the owner, the role and the state transitions. The client never sends them.
- **Configuration comes from the environment** from the first commit. No secrets in git, ever.

Next, you'll build the API's roles and permissions, and learn the mistakes that most often get through.
