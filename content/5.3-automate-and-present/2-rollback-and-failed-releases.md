---
title: Rollback and Failed Releases
---

# Rollback and Failed Releases

Every release you ship is a small bet that nothing breaks. Some will lose. The difference between a calm recovery and a bad night is whether you **planned for the failure** and **practised it**.

The milestone rubric asks for a rollback that was **demonstrated, not just documented**: you deploy a bad release on purpose, the check catches it, and the previous version comes back. This lesson shows you why releases fail, how rollback works with the script from lesson 1, and the part rollback can't fix.

## 1. How releases fail

| Failure | Do tests catch it? | What catches it |
|---|---|---|
| A bug in the code | Often | CI |
| The app builds but **won't start** (bad config, a missing variable, a wrong port) | No. Tests don't run the container | The post-deploy **health check** |
| A **migration** fails on real data | Rarely, since test data is tiny | The deploy itself, and your backup |
| A dependency or the image is broken | Sometimes | The health check |
| It works, but is **slow** under real load | No | Monitoring (lesson 3) |
| It works and is **wrong** (a logic or UI mistake) | Only if you tested that | A person, and then a rollback |

The first rows are exactly why you have a health check that compares versions. The last row is why you also need a **manual** way back.

## 2. Two kinds of rollback

### Automatic: the deploy script restores the last good version

You already built this in lesson 1. When a new version doesn't report itself healthy, `deploy.sh` runs the same release steps for the **previous** SHA, writes a `ROLLED BACK` line to `releases.log`, and exits non-zero so the pipeline shows red.

This covers the "won't start" family: a mistake that makes the app unhealthy.

### Manual: you decide to go back

Sometimes a release is "healthy" and still wrong. Nothing in software can tell that for you. You notice (a user report, a failed demo, something in the logs), and you go back deliberately. The rollback workflow does this, by deploying an earlier commit through the same script and the same checks:

```yaml
# .github/workflows/rollback.yml
name: Roll back production

on:
  workflow_dispatch:
    inputs:
      commit_sha:
        description: "Full 40-character commit SHA of a release that worked"
        required: true
        type: string

permissions:
  contents: read
  packages: read

jobs:
  rollback:
    runs-on: ubuntu-latest
    environment: production
    concurrency:
      group: production
      cancel-in-progress: false
    env:
      TARGET: ${{ secrets.DEPLOY_USER }}@${{ secrets.DEPLOY_HOST }}
      SHA: ${{ inputs.commit_sha }}      # passed through the environment, never pasted into a script
    steps:
      - name: Check the input
        run: |
          if ! [[ "$SHA" =~ ^[0-9a-f]{40}$ ]]; then
            echo "commit_sha must be a full 40-character commit SHA"
            exit 1
          fi

      - name: Set up SSH
        env:
          SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$SSH_KEY" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          printf '%s\n' "$KNOWN_HOSTS" > ~/.ssh/known_hosts

      - name: Let the server pull that release's images
        env:
          TOKEN: ${{ secrets.GITHUB_TOKEN }}
          ACTOR: ${{ github.actor }}
        run: printf '%s' "$TOKEN" | ssh "$TARGET" "docker login ghcr.io -u $ACTOR --password-stdin"

      - name: Deploy that release, verify it
        run: ssh "$TARGET" "cd ~/app && git fetch --quiet origin && git reset --hard --quiet $SHA && bash ./scripts/deploy.sh $SHA"

      - name: Remove the registry login from the server
        if: always()
        run: ssh "$TARGET" "docker logout ghcr.io"
```

Run it from the repository's **Actions** tab, choose "Roll back production", and paste the SHA.

Why it takes the input through `env:` and validates it: the SHA is typed by a person, and a value pasted straight into a shell command can run as code. A strict 40-hex-character check removes that risk entirely.

In an emergency, with no GitHub access at all, you can do the same by hand on the server:

```bash
cd ~/app
bash ./scripts/deploy.sh <good-sha>
```

### Finding the last good SHA

```bash
cat ~/app/releases.log          # every deploy and rollback, with timestamps
cat ~/app/.current_release      # what is running now
git log --oneline -10           # recent commits
```

`releases.log` is your memory of what happened. Each line is `time deployed <sha>` or `time ROLLED BACK to <sha> after failed <sha>`. A tag that exists in the registry is a tag you can go back to, and GitHub keeps your images until you delete them.

## 3. Practise it: a bad release, on purpose

You should do this once before you need it. Do it in a quiet moment on your own project.

### Drill A: a release that won't start (automatic rollback)

Make a change that passes every test and still breaks the running app. Changing the port Gunicorn listens on is a good one, because nothing in your unit tests starts Gunicorn:

1. On a branch, in `compose.yaml`, change the backend command's `--bind 0.0.0.0:8000` to `--bind 0.0.0.0:8001`.
2. Open a pull request. **CI passes.** (That's the lesson: the tests were green, and the release is broken.)
3. Merge it and watch the Actions run. The build succeeds. The deploy starts.
4. The backend never becomes healthy, so the script restores the previous release and the **deploy job turns red**.
5. Check the evidence:

```bash
cat ~/app/releases.log          # a ROLLED BACK line
cat ~/app/.current_release      # the previous SHA
curl https://yourdomain/api/health/   # status ok, and the OLD version
```

6. Revert your change (a new pull request), merge, and confirm it deploys cleanly.

Expect the site to be **down for a minute or two** while this happens. The deploy script recreates containers, so there is a gap between the old version stopping and the old version coming back. That is the **recreate** strategy: simple, and it has downtime. Strategies without downtime (rolling, blue-green) need a second copy of your stack running at once, and a single small server can't afford that. You'll mention this trade-off in your defence.

### Drill B: a release that is healthy and wrong (manual rollback)

1. Ship a harmless visible mistake, such as the wrong heading text on the ticket list, through the normal pipeline. It passes CI and the health check, so it deploys successfully.
2. Pretend a user has reported it. Find the previous SHA in `releases.log`.
3. Run the **Roll back production** workflow with that SHA.
4. Confirm `/api/health/` shows the old version and the heading is back.
5. Fix forward properly in a new pull request.

### What to keep as evidence

- The failed Actions run (red) and the `releases.log` lines
- The health endpoint output after recovery, showing the SHA
- A screenshot or note of how long the site was unavailable

## 4. The part rollback can't undo: your data

Switching the **code** back is easy. The **database** doesn't go back with it.

Suppose release N renames the `title` column to `subject`. The migration runs when the backend starts, so the data now lives in `subject`. You roll back to release N-1, whose code still reads `title`. **It crashes.** The old code is back, and the old database isn't.

The fix isn't a smarter rollback. It is to **change the database in steps**, so that old and new code both work during the change. This is called **expand and contract**:

| Release | Database change | Old code works? | New code works? |
|---|---|:-:|:-:|
| 1. **Expand** | Add the new column `subject`, and copy the data into it. **Keep** `title` | Yes | Yes |
| 2. **Switch** | New code reads and writes `subject` (and still fills `title`) | Yes | Yes |
| 3. **Contract** | Remove `title`, once no running version uses it | No | Yes |

Each release can be rolled back to the one before it safely. In Django, step 1 is two migrations rather than a rename:

```python
# 0007_add_subject.py
from django.db import migrations, models


def copy_title_to_subject(apps, schema_editor):
    Ticket = apps.get_model("tickets", "Ticket")
    Ticket.objects.filter(subject="").update(subject=models.F("title"))


class Migration(migrations.Migration):
    dependencies = [("tickets", "0006_previous")]

    operations = [
        migrations.AddField(
            "ticket", "subject",
            models.CharField(max_length=200, blank=True, default=""),
        ),
        migrations.RunPython(copy_title_to_subject, migrations.RunPython.noop),
    ]
```

A few rules of thumb:

- **Adding** a nullable or defaulted column is safe for old code. **Removing, renaming or tightening** (NOT NULL) a column is not. Do those last, in a later release.
- **Never combine** a destructive migration with the code that needs it in one release.
- **Big data changes need their own plan.** A migration that rewrites millions of rows can lock a table for a long time.

### How migrations run in a deploy, and what a failed one does

You need to be able to explain this clearly, because the milestone asks for it.

1. `deploy.sh` **backs up the database first**, and stops if it can't.
2. It starts the new backend container. **The container's start command runs `migrate` before Gunicorn** (week 2), so the migrations run as part of starting the new version.
3. On PostgreSQL, Django runs **each migration inside a transaction**. If a migration fails part-way, that migration is **undone automatically**, and the database stays at the previous migration.
4. The failed migration means `migrate` exits with an error, so Gunicorn never starts, the backend is never healthy, and the deploy script **restores the previous version**.

That's a good outcome: the old code and the old schema agree. Two cases are *not* covered by that safety:

- **A migration that succeeded and then the release failed a later check.** The schema has moved on, and the old code has to cope with it. That's what expand and contract is for.
- **A migration that isn't wrapped in a transaction** (for example, one marked `atomic = False`, or certain index operations). A failure there can leave the change half-applied. Avoid those unless you know why you need them, and take extra care.

Also remember that migrations run **once per backend start**. With a single backend container that's simple. If you ever ran several, they could race, which is why larger systems run migrations as a separate release step before starting new containers.

### Your safety net: the backup

`deploy.sh` backs up the database before every release (and stops if it can't). If a release does damage that code can't undo, the last resort is to **restore** that backup, using the drill from week 2. You lose whatever happened since the backup, which is why the backup's age is the RPO you wrote down in decision record #3.

### Other things rollback doesn't undo

| What happened | Rolled back? |
|---|---|
| Emails already sent by the new version | No |
| Files uploaded to the bucket | No |
| Celery tasks already queued | They run on whichever code picks them up. Old workers can receive tasks from new code. Keep task signatures backward compatible |
| Cached values | Possibly stale. Your version prefix on cache keys (week 1) is the safeguard |

## 5. Roll back, or fix forward?

| Roll back when | Fix forward when |
|---|---|
| Many users are affected right now | The fix is small, clear and quick |
| You don't yet know the cause | The release has already changed data that old code can't read |
| The previous version is safe with the current data | A rollback would itself need a risky restore |

Whatever you pick, **decide quickly and say what you're doing**. A written runbook removes the guessing under pressure.

## 6. Write a short runbook

A runbook is a page you can follow while stressed. Put it in `docs/runbook.md`:

```markdown
# Runbook

## Is it up?
- https://yourdomain/api/health/ should show status "ok"
- docker compose ps (on the server) should show every service healthy

## A release went wrong
1. Is the site serving the previous version? (curl /api/health/ and read "version")
2. If yes and it's fine: the automatic rollback worked. Read the failed deploy log.
3. If it's up but wrong: run the "Roll back production" workflow with the SHA from releases.log.
4. If the deploy is stuck or the server is unreachable: SSH in, then
   bash ./scripts/deploy.sh <good-sha>
5. If the data is damaged: stop. Restore the latest backup (see restore steps below).

## Restore the database
(link to or paste the restore drill from the week 2 backup steps)

## Who and how
- Owner: <you>
- Where logs are: docker compose logs backend / worker / web
- Where releases are recorded: ~/app/releases.log
```

Keep it short and true. A long runbook nobody has tested is as useless as no runbook.

## Gotchas

| Symptom | Likely cause |
|---|---|
| Rollback ran but the site is still broken | The problem was data (an applied migration), not code. See section 4 |
| Rollback fails with `manifest unknown` | That SHA was never built, or the image was deleted from the registry |
| Rollback is rejected by the workflow | The input isn't a full 40-character SHA. Copy the whole value |
| The deploy waited and failed, and the site is down for minutes | Expected with the recreate strategy. Plan for it, and say so |
| `releases.log` is empty | No deploy has succeeded through the script yet |
| The script says "currently: nothing" | `.current_release` doesn't exist yet, so there's nothing to roll back to on the first deploy |
| Old and new worker code disagree about a task | The task's arguments changed in the release. Keep old arguments working for a release |

## Apply to your project

- [ ] `rollback.yml` committed, and you can run it from the Actions tab
- [ ] **Drill A done:** a bad release deployed on purpose, caught by the health check, and the previous version restored automatically
- [ ] **Drill B done:** a healthy-but-wrong release rolled back manually
- [ ] Evidence kept: the red run, the `releases.log` lines, the health output, and how long the site was down
- [ ] You can explain, for your own project, one migration you would split into expand, switch and contract
- [ ] `docs/runbook.md` written, and short enough to use

## Key Takeaways

- **Tests don't catch a container that won't start.** The post-deploy health check does.
- **Automatic rollback handles "unhealthy". A manual rollback handles "healthy but wrong".**
- **Practise a bad release before you have a real one.** An untested rollback is only a hope.
- **Rollback restores code, not data.** Use expand and contract so old code survives a migration.
- **The backup is the last resort,** and its age is your real data-loss window.
- **Recreate-style deploys have downtime.** Know it, measure it, and be ready to defend it.

Next, you'll make the running system observable, so that you find out about problems before your users tell you.
