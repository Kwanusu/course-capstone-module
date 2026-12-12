---
title: "Docker Compose: The Full Stack"
---

# Docker Compose: The Full Stack

Your project is five things that have to run together: the web server (NGINX), the Django backend, the Celery worker, Postgres and Redis. **Docker Compose** describes all five in one file and starts them with one command, and it's the same description in development and on the server.

By the end of this lesson, `docker compose up --build` gives you your whole product at `http://localhost:8080`.

```
Browser ──▶ web (NGINX) ──┬─▶ static React files  (/)
                          └─▶ backend (Gunicorn)  (/api/, /admin/, /static/)
                                 │      ▲
                                 ▼      │
                          db (Postgres)   redis ◀── worker (Celery)
```

Only `web` is reachable from outside. The others talk to each other on a private network that Compose creates.

## 1. Three files, one stack

| File | Loaded | Contains |
|---|---|---|
| `compose.yaml` | always | The stack itself: all five services. Identical everywhere |
| `compose.override.yaml` | automatically in development | Things only dev needs: published ports |
| `compose.prod.yaml` | on the server | Things only production needs: HTTPS, ports 80 and 443 |

This is how the brief's "separate settings for development and production" is met without two diverging copies of the stack. The shared part is written once.

In lesson 1 of week 1 you made a `compose.yaml` with just `db` and `redis`. Replace it with the one below, and move the published ports into the override file.

### `compose.yaml`

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

  backend:
    build: ./backend
    env_file: .env
    environment:
      # Inside Compose, services reach each other by NAME, not localhost.
      POSTGRES_HOST: db
      CELERY_BROKER_URL: redis://redis:6379/0
      CACHE_URL: redis://redis:6379/1
    command: >
      sh -c "python manage.py migrate --noinput &&
             python manage.py collectstatic --noinput &&
             gunicorn config.wsgi:application --bind 0.0.0.0:8000 --workers 3
             --access-logfile - --error-logfile -"
    volumes:
      - media:/app/media
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/api/health/')"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 30s
    restart: unless-stopped

  worker:
    build: ./backend
    env_file: .env
    environment:
      POSTGRES_HOST: db
      CELERY_BROKER_URL: redis://redis:6379/0
      CACHE_URL: redis://redis:6379/1
    command: celery -A config worker --loglevel=info --concurrency=2
    volumes:
      - media:/app/media
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_healthy }
    restart: unless-stopped

  web:
    build:
      context: ./frontend
      target: web-local
    depends_on:
      backend: { condition: service_healthy }
    restart: unless-stopped

volumes:
  pgdata:
  media:
```

### `compose.override.yaml`

```yaml
# Development only. Compose loads this automatically with `docker compose up`.
services:
  db:
    ports:
      - "127.0.0.1:5432:5432"
  redis:
    ports:
      - "127.0.0.1:6379:6379"
  web:
    ports:
      - "8080:80"
```

(You can validate any Compose file without starting anything: `docker compose config` prints the final merged result, or tells you what's wrong.)

## 2. The ideas inside that file

### Services reach each other by name

```yaml
environment:
  POSTGRES_HOST: db
  CELERY_BROKER_URL: redis://redis:6379/0
```

Compose gives every service a DNS name equal to its service name. From `backend`, Postgres is at `db:5432` and Redis at `redis:6379`.

> **The `localhost` trap.** Inside a container, `localhost` means *that container*. Your `.env` says `POSTGRES_HOST=localhost`, which is right when Django runs on your laptop (week 1) and wrong inside a container. That's why the `environment:` block **overrides** those values for the containers. Keep `.env` for the host, and let Compose supply the service names.

### Don't publish what doesn't need publishing

Look at what's published in the **shared** file: nothing. The database and Redis have no `ports:` in `compose.yaml` at all. They're reachable from other containers, and from nothing else. The override file publishes them only on `127.0.0.1`, so your laptop's own tools can connect and nobody else can.

On a server this matters a great deal. **Docker bypasses the server's firewall** for published ports, so `ports: "5432:5432"` can expose your database to the whole internet even when your firewall says otherwise (lesson 5 explains why). The safe habit is that production publishes only the web server's ports 80 and 443.

### Health checks and start order

`depends_on` with `condition: service_healthy` waits until the dependency's health check passes, not just until its container exists. A database container is "started" long before it can accept connections, and without this your backend would crash on its first migration.

The backend's own health check calls the `/api/health/` endpoint you built in week 1, so a backend that can't reach Postgres or Redis is reported **unhealthy**, and `web` won't start until it's healthy.

`depends_on` only orders the **start**. It can't stop Postgres from dying later, so your app still has to cope with a lost connection, which is what `restart: unless-stopped` and the health checks are for.

### Migrations run when the backend starts

```yaml
command: sh -c "python manage.py migrate --noinput && python manage.py collectstatic --noinput && gunicorn ..."
```

The `&&` chain stops at the first failure, so Gunicorn won't start on a half-migrated database. The **worker doesn't run migrations**: it uses the same image but a different command, and the backend owns the schema.

This is fine for one backend container. With several, they would race to migrate on startup, which is one reason real deployments run migrations as a separate release step. Week 3 returns to this.

### Volumes keep data alive

```yaml
volumes:
  pgdata:    # the database
  media:     # uploaded files in development
```

A container's own file system disappears with it. A **named volume** lives outside, and survives `docker compose down`:

| Command | Containers | Volumes (your data) |
|---|---|---|
| `docker compose down` | removed | **kept** |
| `docker compose down -v` | removed | **deleted** |
| `docker compose up --build` | rebuilt | kept |

> **`-v` deletes your database.** Use it deliberately, on your laptop, to start fresh. Never on the server.

In production the `media` volume isn't used for uploads, because they go to object storage (lesson 4). It stays in the shared file so that development works the same way.

### Everything from `.env` goes into the containers

`env_file: .env` passes **every** variable in `.env` into the container, including ones it doesn't need. That's simple, and acceptable for this project, but it means a secret meant for one service is visible to all of them. Remember it when you add credentials in lesson 4: if you later split services, give each only what it needs.

## 3. The NGINX config for development

`web` is NGINX serving your built React app and forwarding API calls to the backend. This is the **local** version, over plain HTTP (the HTTPS one comes in lesson 6):

```nginx
# frontend/nginx/local.conf
upstream backend {
    server backend:8000;
}

server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;
    client_max_body_size 10M;

    # Tell Django about the real request. Without these, Django sees every request
    # as coming from the NGINX container, over HTTP, for the wrong host.
    proxy_set_header Host              $http_host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # The API, the admin and Django's static files go to the backend
    location /api/    { proxy_pass http://backend; }
    location /admin/  { proxy_pass http://backend; }
    location /static/ { proxy_pass http://backend; }
    location /media/  { proxy_pass http://backend; }   # development only (see below)

    # Vite's built files have hashes in their names, so they can be cached for a year
    location /assets/ {
        try_files $uri =404;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # Everything else is the React app. Unknown paths fall back to index.html,
    # so a refresh on /tickets/42 still works (the router handles it in the browser).
    location / {
        try_files $uri /index.html;
    }
}
```

The `proxy_set_header` lines aren't boilerplate:

| Header | Without it |
|---|---|
| `Host` | Django generates wrong absolute URLs, and CSRF checks on the admin fail |
| `X-Real-IP`, `X-Forwarded-For` | Every log line shows NGINX's IP, and IP-based throttling is useless |
| `X-Forwarded-Proto` | Django thinks every request is plain HTTP, which breaks secure cookies and CSRF in production |

**The SPA fallback** (`try_files $uri /index.html`) is what makes refreshing a deep link work. Without it, NGINX looks for a file called `tickets/42`, doesn't find one, and returns 404. It was the "deep links 404 after build" gotcha from week 1.

**`/media/` is development only.** With `DEBUG=1`, Django can serve uploaded files if you add one line to your root URLs:

```python
# config/urls.py
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # ... your routes ...
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)   # does nothing when DEBUG is off
```

In production, files come from object storage and this route does nothing.

## 4. Run it

```bash
cp .env.example .env            # if you haven't already
docker compose up --build
```

The first build is slow (it downloads images and installs packages). Watch for the backend's health check to pass. Then:

```bash
docker compose ps                                   # all services "healthy" or "running"
docker compose exec backend python manage.py createsuperuser
```

Open **http://localhost:8080** and check each of these:

- [ ] The React app loads, and you can register and log in
- [ ] **Refresh on a deep link** such as `/tickets/1`. It still works (the SPA fallback)
- [ ] `http://localhost:8080/api/health/` returns `{"status": "ok", ...}`
- [ ] `http://localhost:8080/admin/` loads **with its CSS** (WhiteNoise is working)
- [ ] Upload a file. It appears, and is still there after `docker compose down` then `docker compose up`
- [ ] Trigger your Celery task, then `docker compose logs worker`. The work shows up there
- [ ] `docker compose stop redis`. `/api/health/` returns 503. Then `docker compose start redis` and it recovers

That last one is your week 1 health check, now running on real infrastructure.

### Useful commands

```bash
docker compose logs -f backend        # follow one service's logs (Ctrl+C to stop)
docker compose logs --tail=50 worker
docker compose exec backend sh        # a shell inside a running container
docker compose restart worker         # restart just one service
docker compose up -d --build backend  # rebuild and restart just one service
docker stats --no-stream              # memory per container: compare with your budget from lesson 1
```

Compare `docker stats` with the memory budget you wrote for decision record #2. If your real numbers differ a lot, update the record.

### Your two ways of developing

| | How | Good for |
|---|---|---|
| Host-run (week 1 way) | `docker compose up -d db redis`, then run Django, the worker and Vite yourself | Fast edits, debugging, hot reload |
| Full stack | `docker compose up --build` | Checking that what you ship works, before you ship it |

The second is the one that counts for the milestone. Before any deployment, run the full stack and run through the checklist above.

## Gotchas

| Symptom | Likely cause |
|---|---|
| Backend can't connect to Postgres or Redis | A `localhost` host in the container. Use the service name |
| `502 Bad Gateway` from NGINX | The backend is down or still starting. Check `docker compose logs backend` |
| `web` never starts | It waits for a healthy backend. Run `docker compose ps` and read the backend's logs |
| Backend is "unhealthy" but runs | The health endpoint is returning 503, so something it checks is down. Or `ALLOWED_HOSTS` is missing `localhost` (see below) |
| Admin works but has no CSS | WhiteNoise middleware missing, or `collectstatic` failed |
| Database empty after restarting | You used `down -v` |
| Code changes don't appear | Containers use the image you built. Rebuild: `docker compose up --build` |
| Change to `.env` doesn't take effect | Recreate the container: `docker compose up -d` (restarting alone isn't enough) |
| Worker uses stale task code | Rebuild and restart it. It holds old code in memory |
| Port already in use | Something else is on 8080, 5432 or 6379. Stop it, or change the left-hand number |

**`ALLOWED_HOSTS` and the health check.** The backend's health check calls `http://localhost:8000` *from inside the container*, so Django sees `Host: localhost`. In production, `ALLOWED_HOSTS` will list your domain, and **must also include `localhost`**, or the check fails with a 400 and the backend is marked unhealthy forever. It's harmless to include, since external traffic can't spoof it past NGINX.

**On Windows**, if you set `COMPOSE_FILE` locally, the separator is `;` instead of `:`. You will use that variable on the Linux server in lesson 6, where `:` is right.

## Apply to your project

- [ ] `compose.yaml`, `compose.override.yaml` and `frontend/nginx/local.conf` written for your project
- [ ] `docker compose config` shows no errors
- [ ] `docker compose up --build` starts all five services, and the backend is healthy
- [ ] Every item in the checklist in section 4 passes, including the deep-link refresh and the Redis outage
- [ ] Only `web` publishes a port in the shared file. The database and Redis are published only in the override, on `127.0.0.1`
- [ ] The `.env` still has no real secrets committed. `.env.example` lists every variable
- [ ] `docker stats` numbers compared with your decision record #2 estimate

## Key Takeaways

- **One file describes the whole stack.** Shared in `compose.yaml`, with small overrides for dev and production.
- **Services find each other by name.** `localhost` inside a container means itself.
- **Publish only what must be public.** Databases and Redis are never published in production.
- **Health checks plus `depends_on: service_healthy`** give you a reliable start order.
- **Volumes keep data across rebuilds. `down -v` deletes it.**
- **NGINX serves the React build, forwards `/api/`, and falls back to `index.html`** so deep links survive a refresh.
- **Test the full stack locally** before deploying it anywhere.

Next, you'll decide where the database and the uploaded files live in production, and protect them.
