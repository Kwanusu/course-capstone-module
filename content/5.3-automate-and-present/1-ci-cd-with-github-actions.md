---
title: CI/CD with GitHub Actions
---

# CI/CD with GitHub Actions

Right now you deploy by SSHing in, pulling and rebuilding by hand. That works until you're tired, rushed or someone else has to do it. This lesson automates it so that **merging to `main` tests your code, builds it, deploys it, and checks that it's actually running**.

```
 you merge to main
        │
        ▼
 ┌─────────────┐   fail → nothing is built or deployed
 │  Test       │
 └──────┬──────┘
        ▼
 ┌─────────────┐   backend + web images, tagged with the commit SHA
 │  Build      │──▶ registry (GHCR)
 └──────┬──────┘
        ▼
 ┌─────────────┐   SSH in, run scripts/deploy.sh <sha>
 │  Deploy     │──▶ server pulls those exact images, starts them,
 └──────┬──────┘     then asks /api/health/ "which version are you?"
        ▼
   healthy and reporting the new version? ── no ──▶ put the old version back
```

You have the pieces already: tests (week 1), images (week 2), and a health endpoint (week 1). This lesson connects them.

## 1. Four ideas

| Idea | What it means here |
|---|---|
| **CI** (continuous integration) | Every pull request runs your tests automatically, so a failing change is visible before it's merged |
| **CD** (continuous deployment) | A merge to `main` ships to production without manual steps |
| **Build once, deploy that exact build** | Images are built in CI, tagged with the **commit SHA**, and the server runs *those* images. It never builds its own |
| **Verify, don't assume** | A green pipeline means the *deploy command* ran. Only the health check proves the *new version is serving* |

**Why the commit SHA as the tag?** A SHA is unique and permanent. `latest` is a moving label that can mean different things on different days. When something breaks, "what was running?" must have exactly one answer, and rolling back means "run the SHA from before".

## 2. Two small changes to your app first

### The health endpoint reports its version

An old container is perfectly capable of answering `200 OK`. After a deploy that silently failed to replace it, a health check that only asks "are you up?" says yes, and you'd think you'd shipped. So make the endpoint say **which version** is running.

```dockerfile
# backend/Dockerfile: add near the top, after the ENV line
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
```

```python
# core/views.py: in HealthView.get, add the version to the response
import os
...
        return Response(
            {
                "status": "ok" if healthy else "unhealthy",
                "version": os.environ.get("APP_VERSION", "dev"),
                "checks": checks,
            },
            status=200 if healthy else 503,
        )
```

Add a line to your health test so it stays true:

```python
def test_reports_a_version(self):
    self.assertIn("version", self.client.get("/api/health/").json())
```

CI will pass `APP_VERSION=<the commit SHA>` as a build argument, so `curl https://yourdomain/api/health/` will show exactly which commit is live.

### Keep script files runnable on Linux

You'll add shell scripts, and two Windows problems can quietly break them on the server:

1. **Line endings.** A script saved with Windows line endings fails on Linux with `bad interpreter: /bin/bash^M`.
2. **The executable bit.** Windows doesn't have one, so a script committed from Windows can arrive on the server as non-executable, and `git reset` re-applies that every deploy.

Fix both once, and commit the result:

```
# .gitattributes (repository root)
*.sh text eol=lf
```

```bash
git add --renormalize .
git update-index --chmod=+x scripts/backup.sh     # and scripts/deploy.sh once you add it
```

The deploy script below also calls other scripts through `sh` and `bash`, so a lost executable bit can't break a release.

## 3. The workflow file

Workflows live in `.github/workflows/`. This one has four jobs. Each job needs the previous ones to succeed, and `permissions` start at the minimum and are widened only where needed.

```yaml
# .github/workflows/cicd.yml
name: CI/CD

on:
  pull_request:
  push:
    branches: [main]

# Start with no permissions, and give each job only what it needs.
permissions:
  contents: read

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: test_db
          POSTGRES_USER: test_user
          POSTGRES_PASSWORD: test_password
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U test_user -d test_db"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
    env:
      DJANGO_SECRET_KEY: ci-only-not-a-real-secret
      DJANGO_DEBUG: "0"
      DJANGO_ALLOWED_HOSTS: localhost
      POSTGRES_DB: test_db
      POSTGRES_USER: test_user
      POSTGRES_PASSWORD: test_password
      POSTGRES_HOST: localhost
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: pip
          cache-dependency-path: backend/requirements.txt
      - name: Install dependencies
        run: pip install -r requirements.txt coverage
      - name: Check that no migration is missing
        run: python manage.py makemigrations --check --dry-run
      - name: Run the tests with coverage
        run: coverage run manage.py test
      - name: Coverage report
        run: coverage report

  frontend-build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json
      - run: npm ci
      - run: npm run lint --if-present
      - run: npm test --if-present
      - run: npm run build

  build-images:
    needs: [backend-tests, frontend-build]
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v7
      - name: Work out the image names (registry names must be lower case)
        run: echo "IMAGE_PREFIX=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
      - uses: docker/setup-buildx-action@v4
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push the backend image
        uses: docker/build-push-action@v7
        with:
          context: ./backend
          push: true
          build-args: APP_VERSION=${{ github.sha }}
          tags: ${{ env.IMAGE_PREFIX }}-backend:${{ github.sha }}
          cache-from: type=gha,scope=backend
          cache-to: type=gha,mode=max,scope=backend
      - name: Build and push the web image
        uses: docker/build-push-action@v7
        with:
          context: ./frontend
          target: web-prod
          push: true
          tags: ${{ env.IMAGE_PREFIX }}-web:${{ github.sha }}
          cache-from: type=gha,scope=web
          cache-to: type=gha,mode=max,scope=web

  deploy:
    needs: build-images
    runs-on: ubuntu-latest
    environment: production
    permissions:
      contents: read
      packages: read
    # One deploy at a time, and never cancel one that is half done.
    concurrency:
      group: production
      cancel-in-progress: false
    env:
      TARGET: ${{ secrets.DEPLOY_USER }}@${{ secrets.DEPLOY_HOST }}
      SHA: ${{ github.sha }}
    steps:
      - name: Set up SSH
        env:
          SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$SSH_KEY" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          printf '%s\n' "$KNOWN_HOSTS" > ~/.ssh/known_hosts

      - name: Let the server pull this release's images
        env:
          TOKEN: ${{ secrets.GITHUB_TOKEN }}
          ACTOR: ${{ github.actor }}
        run: printf '%s' "$TOKEN" | ssh "$TARGET" "docker login ghcr.io -u $ACTOR --password-stdin"

      - name: Deploy, verify, and roll back if it fails
        run: ssh "$TARGET" "cd ~/app && git fetch --quiet origin && git reset --hard --quiet $SHA && bash ./scripts/deploy.sh $SHA"

      - name: Remove the registry login from the server
        if: always()
        run: ssh "$TARGET" "docker logout ghcr.io"
```

(Action versions move on. These were the current major versions when this was written, so check each action's page on the Marketplace for the latest and read its release notes before upgrading.)

### What the choices are for

| Choice | Why |
|---|---|
| Tests run on **pull requests**, deploy only on **push to `main`** | A pull request gets feedback without shipping anything |
| `needs:` between jobs | Nothing is built unless tests pass, and nothing deploys unless the build succeeds |
| A **Postgres service container** | Tests run against the same database engine you ship, in a disposable container |
| `makemigrations --check` | Fails if you changed a model and forgot to commit its migration. That mistake otherwise surfaces on the server |
| Per-job `permissions` | The test jobs can only read. Only the build job can write packages. A compromised step has little to abuse |
| **Image tag = commit SHA**, plus `APP_VERSION` | What's running is traceable to one commit |
| `${GITHUB_REPOSITORY,,}` | Registries require lowercase names, but GitHub account names often have capitals |
| `concurrency: production` | Two quick merges can't deploy over each other |
| The server logs in to the registry with the **job's own temporary token** | No long-lived registry password is stored on the server, and the login is removed at the end |
| Variables passed through `env:` and not pasted into scripts | Avoids **script injection**, where untrusted text in a `${{ }}` expression becomes shell code |

In CI your test environment has no Redis, so any test that talks to the real cache must override it to local memory (as in week 1 lesson 5). If a test fails only in CI, check for that first.

## 4. The deploy script, on the server

The workflow connects, and this script does the real work. It lives in your repository, so it's versioned and reviewed like any code.

```bash
#!/bin/bash
# Deploy the images built for one commit. If the new version does not report itself
# healthy, put the previous version back. Run on the server, as the deploy user:
#
#     ./scripts/deploy.sh <40-character commit SHA>
#
set -euo pipefail

wait_healthy() {
  local sha="$1" attempt
  for attempt in $(seq 1 24); do
    if curl -fsS "$PUBLIC_URL/api/health/" 2>/dev/null | python3 -c '
import json, sys
d = json.load(sys.stdin)
sys.exit(0 if d.get("status") == "ok" and d.get("version") == sys.argv[1] else 1)
' "$sha"; then
      return 0
    fi
    echo "  attempt $attempt: $sha is not serving yet"
    sleep 5
  done
  return 1
}

release() {
  local sha="$1"
  git fetch --quiet origin || return 1
  git reset --hard --quiet "$sha" || return 1     # this commit's compose files too
  export IMAGE_TAG="$sha"
  docker compose up -d --remove-orphans || return 1    # pulls the images if they are not here yet
  wait_healthy "$sha"
}

main() {
  local sha="${1:-}" prev
  if ! [[ "$sha" =~ ^[0-9a-f]{40}$ ]]; then
    echo "Usage: deploy.sh <40-character commit SHA>" >&2
    exit 2
  fi
  cd "$(dirname "$0")/.."
  set -a; . ./.env; set +a
  prev="$(cat .current_release 2>/dev/null || true)"

  if [[ "${SKIP_BACKUP:-0}" != 1 ]]; then
    echo "==> Backing up the database"
    sh ./scripts/backup.sh          # via sh, so a lost executable bit cannot break it
  fi

  echo "==> Deploying $sha (currently: ${prev:-nothing})"
  if release "$sha"; then
    echo "$sha" > .current_release
    echo "$(date -u +%FT%TZ) deployed $sha" >> releases.log
    echo "==> $sha is live and healthy"
    return 0
  fi

  echo "!! $sha did not become healthy" >&2
  if [[ -n "$prev" && "$prev" != "$sha" ]]; then
    echo "==> Restoring $prev" >&2
    if release "$prev"; then
      echo "$(date -u +%FT%TZ) ROLLED BACK to $prev after failed $sha" >> releases.log
    else
      echo "!! Restoring $prev also failed. Fix it by hand." >&2
      return 3
    fi
  fi
  return 1
}

# One line, so bash has read the whole file before anything runs. The script rewrites
# itself when `git reset` checks out a different commit, and this keeps that safe.
main "$@"; exit $?
```

Read it as a story:

1. **It refuses anything that isn't a full commit SHA.** Whoever or whatever calls it, a typo can't deploy something odd.
2. **It backs up the database first.** If the backup fails, **the deploy stops** before touching production. A release can include a migration, and you want a way back to the data.
3. **`release` starts exactly that commit's images**, then waits up to two minutes for `/api/health/` to say `status: ok` **and** `version: <that SHA>`.
4. **If it is healthy,** the SHA is recorded as the current release, and the log gets a line.
5. **If it isn't,** it puts the previous release back, using the same `release` function, and exits non-zero so the GitHub job turns red. You get a failed pipeline *and* a working site.
6. **If even the old version fails,** it says so and stops. That's the one case that needs a human, and the script doesn't pretend otherwise.

Two details that are easy to miss:

- **Why compare the version?** If the new containers never start, the *old* ones keep answering 200. A check that only looked for "ok" would call that a success. Comparing the version is what makes the check honest. (This was tested for exactly that case.)
- **`docker compose up -d` pulls only what's missing.** Images are tagged with a SHA, which never changes, so "pull if missing" is exactly right. It also means a rollback to a version still on the server works even if the registry login has expired.

## 5. Production Compose: run images, don't build

Production should run the image CI built and tested, not build its own. Change `compose.prod.yaml` so that production uses registry images:

```yaml
# compose.prod.yaml
services:
  backend:
    build: !reset null            # production never builds. It runs the image CI built
    image: ${IMAGE_PREFIX:?Set IMAGE_PREFIX in .env}-backend:${IMAGE_TAG:-unset}

  worker:
    build: !reset null
    image: ${IMAGE_PREFIX:?Set IMAGE_PREFIX in .env}-backend:${IMAGE_TAG:-unset}

  web:
    build: !reset null
    image: ${IMAGE_PREFIX:?Set IMAGE_PREFIX in .env}-web:${IMAGE_TAG:-unset}
    environment:
      CERTBOT_EMAIL: ${CERTBOT_EMAIL:?Set CERTBOT_EMAIL in .env}
      STAGING: ${CERTBOT_STAGING:-1}
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - letsencrypt:/etc/letsencrypt

volumes:
  letsencrypt:
```

`build: !reset null` removes the `build:` section that `compose.yaml` defines, so production can only run a prebuilt image. The worker uses the **same backend image** as the backend, so the same SHA, and always the same code.

`IMAGE_TAG` defaults to `unset`, so that read-only commands such as `docker compose ps` and `docker compose logs` work on the server at any time. If someone runs a plain `docker compose up -d` by hand, it tries to pull a tag called `unset`, fails loudly, and changes nothing. **Deploy with the script**, which always sets the tag.

Add two lines to the server's `.env`:

```bash
IMAGE_PREFIX=ghcr.io/<your-github-name-in-lowercase>/<your-repo-name>
PUBLIC_URL=https://example.com
```

## 6. Set up GitHub

### The CI key and secrets

The pipeline needs its own SSH key to reach the server, separate from yours. Create it on your laptop:

```bash
ssh-keygen -t ed25519 -f ci_deploy -C "github-actions" -N ""
```

- Append `ci_deploy.pub` to `/home/deploy/.ssh/authorized_keys` **on the server**.
- Get the server's host key, so that the pipeline can recognise the real server: `ssh-keyscan -t ed25519 <SERVER_IP>`.
- Then **delete** `ci_deploy` and `ci_deploy.pub` from your laptop once you've stored them (below).

In your repository, go to **Settings, Environments, New environment**, name it `production`, and add these **environment secrets**:

| Secret | Value |
|---|---|
| `DEPLOY_SSH_KEY` | The full contents of the private file `ci_deploy` |
| `DEPLOY_KNOWN_HOSTS` | The output of `ssh-keyscan` |
| `DEPLOY_USER` | `deploy` |
| `DEPLOY_HOST` | Your server's IP or domain |

`GITHUB_TOKEN` is created automatically for each run, so you don't add it.

Secrets in an *environment* can only be used by jobs that declare `environment: production`, which is a useful extra safety. In your environment settings you can also add a **required reviewer**, so that a person approves every production deploy (see the plan note below).

### Make a failing test block the merge

Under **Settings, Branches** (or **Rules, Rulesets**), protect `main`: require a pull request and require the status checks **`backend-tests`** and **`frontend-build`** to pass. Without this, a red check is only a suggestion.

> **Plan limits.** On GitHub's free plan, branch protection, rulesets and required reviewers may only be available on **public** repositories, and the exact limits change. Your repository contains no secrets (you've kept them out of git), so making it public is reasonable. Check GitHub's current documentation for your plan. If you can't enable protection, say so in your README and show the failing check in a pull request as evidence.

### The first real deploy

Your server is currently running the week 2 stack that it built itself. The first pipeline deploy swaps it for registry images:

1. Add the files from this lesson, plus `scripts/deploy.sh` (and the `chmod +x`/`.gitattributes` fixes), on a branch.
2. Open a pull request. Watch the tests run. **Confirm a deliberately failing test turns it red**, then fix it.
3. Merge. Watch **Actions**: tests, build, deploy.
4. When it finishes: `curl https://yourdomain/api/health/` and check that `version` equals the commit SHA of your merge.

If the deploy job fails, read its log from the top. The usual causes are in the table below.

## 7. The result you can show

By the end you should be able to show, live:

- A pull request with a failing test that **cannot be merged**
- A merge that **deploys without you touching the server**
- `/api/health/` returning the SHA of what you just merged
- The Actions run's four green jobs, and no secret anywhere in the logs

## Gotchas

| Symptom | Likely cause |
|---|---|
| Tests pass locally and fail in CI | A missing environment variable, a test using the real Redis cache, or a test depending on data in your local database |
| `bad interpreter: /bin/bash^M` | Windows line endings. Add the `.gitattributes` rule and renormalise |
| `Permission denied` running a script | Lost executable bit. `git update-index --chmod=+x` and commit. The workflow calls it through `bash` anyway |
| `denied: permission_denied` pushing the image | The `build-images` job lacks `packages: write`, or the repository's Actions permissions are restricted |
| `invalid reference format` on build | An upper-case letter in the image name. Use the lowercase step |
| `manifest unknown` on the server | The tag doesn't exist. The build job didn't finish, or `IMAGE_PREFIX` is wrong |
| `Host key verification failed` | `DEPLOY_KNOWN_HOSTS` is missing or is for a different host or key type |
| `Permission denied (publickey)` | The CI public key isn't in the server's `authorized_keys`, or the secret has lost its line breaks or trailing newline |
| Deploy succeeds but the version doesn't change | The new containers didn't start. Read `docker compose ps` and `logs`. The script should have reported it |
| Deploy is slow | No build cache (the `cache-from` lines), or tests that are slow |
| A deploy was started twice | `concurrency` missing. The second deploy waits for the first |

## Apply to your project

- [ ] `APP_VERSION` build argument, and `/api/health/` reports the version, with a test
- [ ] `.gitattributes` and executable bits fixed. `scripts/deploy.sh` committed
- [ ] `.github/workflows/cicd.yml` working. Tests run on pull requests
- [ ] A failing test **cannot be merged**, or you've explained why not (plan limits)
- [ ] The CI key created, and the four secrets stored in the `production` environment. The key deleted from your laptop
- [ ] `compose.prod.yaml` runs registry images. `IMAGE_PREFIX` and `PUBLIC_URL` are in the server's `.env`
- [ ] A merge to `main` deploys, and `/api/health/` shows the new SHA
- [ ] No secret appears in any workflow log or committed file

## Key Takeaways

- **CI tests every pull request. CD ships every merge.** Together they replace the manual routine.
- **Build once and deploy that exact image,** tagged with the commit SHA. Never `latest`, and never build on the server.
- **A health check must prove the *new version* is serving,** not just that something answers.
- **Back up before you deploy,** and stop if the backup fails.
- **Secrets live in GitHub's environment secrets.** Use the job's temporary token for the registry, and give each job the least permissions it needs.
- **Pass values through `env:`,** never paste untrusted text into a script.
- **A pipeline that can't tell it failed is worse than none.** Make it fail loudly, and restore the last good version automatically.

Next, you'll practise the other half of deployment: what happens when a release goes wrong, and how to get back.
