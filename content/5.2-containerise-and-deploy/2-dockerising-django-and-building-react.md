---
title: Dockerising Django and Building React
---

# Dockerising Django and Building React

Right now your project runs because *your machine* happens to have the right Python, Node and packages. A **container image** packages the app with everything it needs, so it behaves the same on your laptop, a classmate's, and the server.

This lesson builds two images:

1. **`backend`**: Django served by Gunicorn. The Celery worker reuses this same image.
2. **`web`**: your React app, built by Node and then served by NGINX. Node is only the *builder*, and it isn't in the final image.

Lesson 3 then runs them together with Postgres and Redis.

If Docker is new to you, the key ideas are: an **image** is a recipe's result (read-only), a **container** is a running copy of an image, and a **Dockerfile** is the recipe. Each instruction creates a **layer**, and Docker reuses a layer when nothing above it has changed, which is why the order of instructions matters for speed.

## 1. The backend image

Add what production needs to `backend/requirements.txt`:

```
gunicorn
whitenoise
```

- **Gunicorn** is the production application server. `runserver` is for development only.
- **WhiteNoise** lets Django serve its own static files (the admin's CSS, for example), so NGINX doesn't need access to Django's file system. It's one less thing to wire up.

```python
# settings.py: add after SecurityMiddleware in MIDDLEWARE
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",
    # ... the rest as before
]

STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"

STORAGES["staticfiles"] = {
    "BACKEND": "whitenoise.storage.CompressedManifestStaticFilesStorage",
}
```

(`STORAGES` is the dict you started in lesson 2 of week 1. You're only replacing the `staticfiles` entry, and the `default` entry for uploaded files is untouched.)

Now the Dockerfile:

```dockerfile
# backend/Dockerfile
FROM python:3.13-slim

# Don't write .pyc files, and don't buffer output. Without PYTHONUNBUFFERED,
# `docker compose logs` can show nothing for a long time, which looks like a hang.
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Dependencies first, so editing code doesn't reinstall every package.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Run as a normal user. If something escapes the container, it isn't root on the host.
RUN adduser --disabled-password --gecos "" appuser \
 && mkdir -p /app/staticfiles /app/media \
 && chown -R appuser:appuser /app
USER appuser

# EXPOSE is documentation only. It publishes nothing.
EXPOSE 8000

CMD ["gunicorn", "config.wsgi:application", \
     "--bind", "0.0.0.0:8000", \
     "--workers", "3", \
     "--access-logfile", "-", \
     "--error-logfile", "-"]
```

Three things to understand here:

**Bind to `0.0.0.0`, never `127.0.0.1`.** Inside a container, `127.0.0.1` means "this container only", so nothing outside can reach it. This is the most common Docker bug: the container is healthy, the logs look perfect, and every request is refused. The same applies to `runserver`.

**The code is copied after the dependencies.** Docker reuses the `pip install` layer unless `requirements.txt` changed. Reverse the order and every code edit reinstalls everything.

**There is no migration step here.** Migrations are a deployment step, and they run when the *backend* starts (lesson 3). The Celery worker uses this same image and must not run them.

### `.dockerignore`

`COPY . .` copies everything in the build context, including things you must never ship:

```
# backend/.dockerignore
.git
.env
.venv/
__pycache__/
*.pyc
media/
staticfiles/
.coverage
htmlcov/
```

> **`.dockerignore` is a security control.** Without it, your `.env` (real secrets) and your whole Git history are copied into the image, which you may later push to a registry. Check what's in an image, don't assume (section 3).

## 2. The web image: build React, serve with NGINX

This is a **multi-stage build**: several `FROM` stages in one file. An early stage does the heavy work, and the final stage copies only the result.

```dockerfile
# frontend/Dockerfile

# ---- Stage 1: build the React app with Node ----
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
# Vite bakes VITE_ variables in at BUILD time, so they must be set here, not at runtime.
ARG VITE_API_BASE_URL=/api
ENV VITE_API_BASE_URL=$VITE_API_BASE_URL
RUN npm run build

# ---- Stage 2 (local): NGINX over plain HTTP ----
FROM nginx:1.27-alpine AS web-local
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx/local.conf /etc/nginx/conf.d/app.conf
COPY --from=build /app/dist /usr/share/nginx/html

# ---- Stage 3 (production): NGINX with automatic HTTPS certificates ----
FROM jonasal/nginx-certbot:latest AS web-prod
COPY nginx/prod.conf /etc/nginx/user_conf.d/app.conf
COPY --from=build /app/dist /usr/share/nginx/html
```

```
# frontend/.dockerignore
node_modules
dist
.env
.git
```

What this gives you:

- **A small final image.** Node, `node_modules` and your source (hundreds of MB) stay in stage 1. The final image holds NGINX and a few static files.
- **No Node server in production.** `dist/` is plain HTML, CSS and JavaScript, and NGINX serves it directly.
- **Two targets from one file.** `web-local` and `web-prod` share the same React build. Compose picks the target (lesson 3), so you test the same files you ship. Production gets its HTTPS-capable NGINX in lesson 6.
- **`npm ci`, not `npm install`.** It installs exactly what's in `package-lock.json`, so builds are repeatable. Commit your lockfile.

Pin your Node version to a current LTS release, and check the tag exists on Docker Hub. The NGINX configs (`nginx/local.conf` and `nginx/prod.conf`) come in lessons 3 and 6.

### The build-time variable

Remember from lesson 3 of week 1 that `VITE_` variables are baked into the JavaScript at build time. That's why `VITE_API_BASE_URL` is a build `ARG` here. For your project it stays `/api` (relative), because NGINX serves the app and the API from the same origin. If you ever need a different value, change it at build time:

```bash
docker build --build-arg VITE_API_BASE_URL=/api ./frontend
```

Setting it only when the container *starts* does nothing, because the JavaScript was already built.

## 3. Build and inspect

```bash
docker build -t myproject-backend ./backend
docker build --target build -t myproject-web-build ./frontend   # just the React build stage
docker images | grep myproject
```

The second command stops after the Node stage, which is enough to prove your React app builds in a clean container. (The `web-local` and `web-prod` stages need the NGINX configs you'll write in lessons 3 and 6, so build those then.) Notice the size of the Node stage, because that's the weight your final web image *doesn't* carry.

Now check what you shipped in the backend:

```bash
# No secrets or Git history baked in:
docker run --rm myproject-backend ls -a /app

# Running as a normal user, not root:
docker run --rm myproject-backend whoami          # expect: appuser

# The layers, and what each one cost:
docker history myproject-backend
```

If you see `.env` or `.git` in the `ls`, your `.dockerignore` isn't working. Fix it and rebuild, and if a real secret was ever in an image you pushed, treat it as leaked and replace it.

You can't run the backend alone yet, because it needs Postgres and Redis. Lesson 3 starts all of it together.

## Gotchas

| Symptom | Cause |
|---|---|
| Container is "up" but every request hangs or is refused | Bound to `127.0.0.1` instead of `0.0.0.0` |
| `docker compose logs` shows nothing for a long time | Missing `PYTHONUNBUFFERED=1` |
| Every code edit makes the build slow | `COPY . .` placed before the dependency install |
| `.env` or `.git` appears inside the image | Missing or wrong `.dockerignore` |
| The React app calls the wrong URL in production | `VITE_` variable set at runtime, not at build time |
| `npm ci` fails | No `package-lock.json` committed, or it's out of date with `package.json` |
| Permission denied writing `staticfiles` or `media` | The directories weren't created and `chown`ed before `USER appuser` |
| Admin pages have no CSS | WhiteNoise middleware missing, or `collectstatic` hasn't run (lesson 3) |

## Apply to your project

- [ ] `gunicorn` and `whitenoise` in `requirements.txt`, and WhiteNoise configured
- [ ] `backend/Dockerfile` and `backend/.dockerignore`. Builds without errors
- [ ] `frontend/Dockerfile` with the `build`, `web-local` and `web-prod` stages, and `frontend/.dockerignore`
- [ ] `package-lock.json` committed
- [ ] The backend image builds, with no `.env` inside and a non-root user. The React `build` stage succeeds

## Key Takeaways

- **An image packages the app and its dependencies,** so it runs the same everywhere.
- **Order instructions for the cache:** dependencies first, code last.
- **Bind to `0.0.0.0` inside containers.**
- **Multi-stage builds keep build tools out** of what you ship. Node builds, NGINX serves.
- **`.dockerignore` keeps secrets and history out of images.** Check, don't assume.
- **`VITE_` variables are fixed at build time,** so they're a build argument.
- **Run as a non-root user.**

Next, you'll run Django, the worker, Postgres, Redis and NGINX together with Docker Compose.
