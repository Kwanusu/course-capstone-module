---
title: Demo Day and Defence
---

# Demo Day and Defence

This is the end of the module: you show your product working, and you defend the decisions behind it. This lesson covers the last gate (Milestone 3), what to submit, how the day runs, and how to handle it when something goes wrong live, which is a normal part of demonstrating real software.

You are scored against two rubrics. Read both before you start:

- [Milestone 3: Automate and operate](../../rubrics/milestone-3-automate.md): the pipeline, rollback, observability and decision records
- [Final: Demo and architecture defence](../../rubrics/final-defence.md): the live demo, the written defence and the questions

## 1. Milestone 3 self-check

Go through the rubric yourself first. Rows marked ★ must reach **Meets**. A quick version:

**Pipeline**
- [ ] A pull request runs the tests, and a failing test **cannot be merged**
- [ ] A merge to `main` builds, deploys, and checks the health endpoint for the **new version**
- [ ] Secrets are in GitHub's environment secrets. None in the repository or the logs
- [ ] A rollback is documented **and demonstrated** (a bad release, caught, and the old one restored)
- [ ] You can explain how migrations run in a deploy, and what happens if one fails

**Operating it**
- [ ] Logs from every service are reachable, with useful levels and a request ID
- [ ] An external monitor checks `/api/health/`, and you've shown it detect a deliberate failure
- [ ] One bottleneck **measured**, one change made, and measured again (decision record #5)

**Writing**
- [ ] All five decision records exist, each with alternatives, cost, and a review trigger, and judged against **your** project
- [ ] `README.md` has: what the product does, local setup, an architecture diagram, an environment variable reference, and deploy and rollback steps
- [ ] A classmate could follow your README setup without asking you anything

Fix any "not yet" **before** demo day, because there won't be time on the day.

## 2. What to submit, and when

| Deliverable | When |
|---|---|
| Public URL and repository | Before demo day |
| `README.md` (complete, as above) | Before demo day |
| `docs/decisions/` with records 1 to 5 | Before demo day |
| `docs/defence.md`, the written defence ([template](../../brief/defence-template.md)) | **Before demo day** (the date set by your instructor) |
| `docs/runbook.md` | Before demo day |
| The live demo and the questions | Demo day |

Submit the written defence **ahead of time**, so that the examiner can read it and ask about *your* specific choices.

## 3. How the day runs

Each learner gets about **20 minutes**: roughly **10 for the demo and 10 for questions**. Your examiner has read your written defence and looked at your repository.

### The demo (about 10 minutes)

You're scored on showing the real thing working. A script keeps you calm and on time:

| Minutes | What you show |
|---|---|
| 0:00 to 1:00 | **The problem and the users**, in one minute. What is this, and who is it for? |
| 1:00 to 4:00 | **Role A's flow** on the live URL, ending with the workflow moving to a new state |
| 4:00 to 6:00 | **Role B's flow**: what a different role sees and does, and one thing they're *not* allowed to do (show the refusal) |
| 6:00 to 8:00 | **Behind the scenes:** an uploaded file in the bucket, the Celery task in the worker log, the cached endpoint being invalidated |
| 8:00 to 9:00 | **The pipeline:** your latest green run, `/api/health/` showing the deployed SHA, and `releases.log` |
| 9:00 to 10:00 | **One minute on what you would fix first** |

Two roles are required. A **deliberate failure and recovery** (for example, stopping Redis and showing the monitor and the health check react, or triggering a bad release and watching the rollback) is an optional extra that scores higher, *if you've rehearsed it*.

### The questions (about 10 minutes)

The examiner asks four to six questions about your project and decisions. Review the question bank in the [defending an architecture](4-defending-an-architecture.md) lesson.

## 4. Preparing

### A few days before

- [ ] Run through the whole demo **twice, on the live site**, with a timer
- [ ] Seed realistic data: a few tickets, bookings, orders, or whatever your domain has, so lists aren't empty
- [ ] Create **demo accounts** for each role, and write the credentials somewhere private (not on screen)
- [ ] Re-read your written defence, and be ready to explain any sentence in it
- [ ] Check that you can open any file in your repository and explain it
- [ ] Don't ship a risky change in the last 48 hours. **Freeze `main`**

### The day before

- [ ] The monitor is green, and `/api/health/` shows `status: ok`
- [ ] The backup ran last night. (Look at the bucket and `backup.log`)
- [ ] Certificates are valid. Disk and memory look normal (`df -h`, `free -h`)
- [ ] You can log in to the server, GitHub, the bucket and the monitor, with no unexpected password or two-factor prompts. Check the codes on your phone
- [ ] A **backup plan**: a short screen recording of the demo working, in case the network fails

### Before you present

- [ ] Close everything you don't need. **Turn off notifications**
- [ ] Open the tabs you'll use, in order: the live site, the Actions run, the bucket, the monitor, a terminal on the server with logs ready
- [ ] Two private browser windows, one logged in as each role
- [ ] Zoom the browser and terminal so that the back of the room can read them
- [ ] Anything with a secret (`.env`, tokens, the cloud console's key page) is **not** visible. Don't open it live

## 5. When something goes wrong live

Something will, at some point. How you react is part of what's scored, and it's easier than it feels.

1. **Stay calm and say what you see.** "That returned an error. Let me check the logs." Narrating is much better than silence.
2. **Use your tools.** `docker compose ps`, the logs, the health endpoint, and your runbook are exactly what you built them for. Diagnosing a live problem well is a real demonstration of skill.
3. **Don't hide it or blame.** A problem you find and explain impresses more than a flawless run that you can't explain.
4. **Time-box it.** If you can't resolve it in about two minutes, say so, switch to the recording or the next part, and carry on. You can return to it in the questions.
5. **Don't fix anything dangerous in a hurry.** No `down -v`, no editing production on the spot unless you're certain.

Common live problems, and what to do:

| Problem | First move |
|---|---|
| The page won't load | Check Wi-Fi first. Then `curl -I` from the terminal. If the site is up, it's the network, so use the backup recording |
| A login fails | You may be using the wrong credentials. Check the role account. Then the backend logs |
| An upload fails | Backend log for `AccessDenied` or `413`. Check the bucket keys and file size |
| The email never shows up | The worker log shows whether the task ran. Email delivery itself is slow or filtered, so show the log instead |
| The pipeline is slow | Show the latest completed green run instead of waiting for a new one |

## 6. After your session

- **Feedback and scoring.** You'll get notes per rubric criterion. A row that was "Not yet" can be fixed and resubmitted. Your instructor will tell you the deadline, and the outcome rules are at the bottom of the [final rubric](../../rubrics/final-defence.md).
- **Keep your work.** Your repository, README, records and defence are a portfolio. Remove anything private first, and check there are no secrets in history.
- **Shut down what you don't need.** After you've been scored, go through your provider's billing page and delete what you no longer need: the server, the **static IP** (it may be billed when unattached), snapshots, buckets and the domain's auto-renewal if you don't want it. Check again a week later that nothing is still billing. Forgotten resources are the most common source of surprise bills.
- **Write a reflection** (half a page): what you'd do differently, what you learned, and what you'd build next.

## Apply to your project

- [ ] Milestone 3 self-check done, with every ★ at Meets
- [ ] All five decision records, the README, the runbook and `docs/defence.md` submitted
- [ ] The demo rehearsed twice on the live site, within ten minutes
- [ ] A backup recording of the demo
- [ ] Demo accounts and data ready, and no secret visible on screen
- [ ] Practised answers to the question bank, and a thirty-second explanation of any file
- [ ] A plan for shutting down paid resources after scoring

## Key Takeaways

- **Fix the gaps before demo day.** Self-check against the rubrics.
- **Submit the written defence early,** so the questions are about *your* choices.
- **Script and time your demo.** Two roles, the workflow, the behind-the-scenes proof, and the pipeline.
- **A live failure is survivable.** Narrate, use your logs and runbook, time-box it, and move on.
- **Honest and specific beats polished and vague.**
- **Clean up after yourself:** delete paid resources once you've been scored.

You've built a full product, shipped it, automated it, and defended it. That's the whole path from idea to production, and now it's yours.

Good luck.
