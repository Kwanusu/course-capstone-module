---
title: Defending an Architecture
---

# Defending an Architecture

You've built the product, shipped it, automated it, and made decisions all along the way. The last skill is **explaining and defending those decisions**: saying why this design fits this project, where it is weak, and what you'd change.

This isn't a presentation of features. It's closer to a conversation with a sceptical colleague who asks "why did you do it that way?" and means it. The people who do well aren't those with the fanciest system. They're the ones who understand their own.

You are scored on three things (see [`rubrics/final-defence.md`](../../rubrics/final-defence.md)): a **demo**, a **written defence** and **live questions**. This lesson prepares the second and third. The next lesson covers demo day.

## 1. What a good defence does

| It does | It doesn't |
|---|---|
| Ties every choice to a **requirement of this project** | Say "it's industry standard" or "the course used it" |
| Names the **alternative** you rejected, and why | Present the design as the only possible one |
| Says what the choice **costs**, in money, risk and effort | Hide the trade-offs |
| Admits real **weaknesses**, and ranks them | Claim there aren't any |
| Uses **your own numbers** (your measurements, your prices) | Quote general facts that could describe any project |
| Says "I don't know, and here's how I'd find out" when true | Bluff |

Honesty scores higher than polish. A weakness you name and have a plan for shows understanding, and one you hid and were asked about shows the opposite.

## 2. The architecture diagram

One diagram should let a stranger understand your system. It's also a required part of your README and your written defence.

**It must show:**

- Every **component**: browser, DNS, NGINX, Django (Gunicorn), the Celery worker, Postgres, Redis, object storage, the email provider, GitHub Actions and the image registry
- The **direction of each flow**, and what travels (HTTPS, SQL, tasks, files)
- Which parts are **public** and which **private** (the database and Redis are never public)
- The **boundary** of the server, so it's clear what is on one machine and what isn't

You can draw it with any tool. Mermaid is convenient because it's text, lives in your repository, and GitHub draws it in the README:

````markdown
```mermaid
flowchart LR
  U["Browser"] -->|"HTTPS 443"| N["NGINX<br/>React files + proxy"]
  subgraph Server["VPS: one server, Docker Compose"]
    N -->|"/api, /admin, /static"| B["Django + Gunicorn"]
    B --> P[("Postgres")]
    B --> R[("Redis: cache + queue")]
    R --> W["Celery worker"]
    W --> P
  end
  B -->|"uploads, signed URLs"| S3[("Object storage")]
  W -->|"SMTP"| M["Email provider"]
  GH["GitHub Actions"] -->|"SSH deploy"| Server
  GH -->|"push images"| REG[("Registry")]
  DNS["Cloudflare DNS"] -.->|"name to IP"| U
```
````

Change it to match **your** system. Remove what you don't have and add what you do. A diagram that doesn't match the deployed system is worse than none, because an examiner will notice the gap.

**Check it:** pick any arrow and ask "what does this carry, and what happens if it breaks?" If you can't answer, you don't yet understand that part of your own system.

## 3. Turn your records into an argument

Your five decision records are the raw material. In the defence, you compress each into one short argument:

> Because **[a requirement of my project]**, I chose **[option]** over **[alternative]**. I accept **[the trade-off]**. It costs about **[amount]** a month (prices checked **[date]**). I'd revisit it if **[trigger]**.

For example (a different project):

> Because the organiser can tolerate losing a day of bookings and the budget is under $15 a month, I chose a Postgres container with nightly off-server backups over managed Postgres. I accept that a server failure means downtime until I restore, which I measured at 22 minutes. It costs nothing extra beyond the server and storage for 30 backups. I'd revisit it if data grows above 20 GB or the organiser needs less than an hour of acceptable loss.

Every part of that sentence can be questioned, and every part has an answer. That's the standard to aim for.

## 4. Your weaknesses

You will be asked about them, so find them first. For a single-server Docker Compose system, the honest list usually includes some of these:

| Weakness | The honest question |
|---|---|
| **One server** | If it dies, how long are you down, and how do you rebuild? |
| **Downtime during deploys** | How long, and is that acceptable for your users? |
| **Backups and your provider** | Are the backups somewhere that survives the server and your account? |
| **Secrets in a `.env` file on the server** | Who can read it? What happens if the server is compromised? |
| **One person is the operations team** | What happens if you're unavailable? |
| **No autoscaling** | What happens during a traffic spike? |
| **Single region** | What if the whole data centre has a problem? |
| **A long-lived CI key** | What can it do if leaked? |
| **Unscanned images or dependencies** | How would you know a package had a vulnerability? |

For each one you choose to discuss, work out: **how likely**, **how bad**, **what it would cost to fix**, and **whether you accept it**. Accepting a risk is a perfectly good answer when it's deliberate and you can say why. Then **rank your top three** and say which you'd fix first.

## 5. What happens when things fail

For each part of the system, know four things: what users see, how *you* find out, how you recover, and how long it takes. Fill in a table like this with your own answers, and use **measured** times from your drills (the restore drill, the rollback drill) wherever you have them:

| Failure | Users see | You find out by | Recovery | Time |
|---|---|---|---|---|
| Postgres container dies | Errors on every request | Health monitor alert | Restart it, or restore the latest backup | |
| Redis down | Health 503, no cache, no emails queued | Monitor alert | Restart. Cache refills, tasks resume | |
| Celery worker down | Everything works but no emails | Queue length grows | Restart the worker. Queued tasks then run | |
| Bad release | 502 or wrong behaviour | Failed deploy, health check | Automatic or manual rollback | |
| Server lost | Total outage | Monitor alert | Rebuild from the runbook, restore the backup | |
| Disk full | Writes fail | Disk check | Prune, rotate logs | |

The last column is where most people have a blank. A time you measured is far more convincing than "a few minutes".

## 6. Cost, today and at 10 times

State your **monthly cost today**, line by line (server, domain, storage, backups, anything else), with the date you checked the prices. Then estimate it at **ten times the usage** and say which lines change and which don't. Usually, storage and transfer grow with usage while the server and domain stay flat until you outgrow the server. Where the jump happens tells you what your scaling plan really is.

## 7. The written defence

Two to three pages, using the [defence template](../../brief/defence-template.md). It has nine short sections:

1. What it is, and what it must do (with numbers)
2. The architecture diagram
3. How one request flows
4. The five key decisions, one paragraph each
5. Cost today and at 10 times
6. Weaknesses and risks, ranked
7. Failure modes
8. What changes at 10 times the load
9. What you'd do with two more weeks

Write it **for someone who hasn't seen your project**. Short and specific beats long and general. Use the numbers you've collected all through the module: your memory budget, your restore time, your rollback time, your load-test results, your prices. If a paragraph could be pasted into someone else's project unchanged, rewrite it.

## 8. The live questions

After the demo, an examiner asks four to six questions about **your** project, including at least one about something unusual in your repository. Practise with these. (The full question bank is in the rubric.)

- A customer guesses another customer's URL. What stops them, and where is it enforced?
- Walk me through what happens from the browser to the response.
- The Celery worker crashes. What do users see, and what happens to the queued work?
- The cache serves stale data. How do you find out, and what changes?
- The server dies at 3 a.m. How do you restore service, and how long does it take?
- Show me how you'd roll back the last release.
- What does this cost per month, and what drives it as you grow?
- Why this database option and not the one you rejected?
- What's the most fragile part of this system?
- What would you do with another two weeks?

### How to answer well

| Do | Avoid |
|---|---|
| **Answer the question asked**, in a sentence or two, then stop | Reciting everything you know about the topic |
| **Point at the real thing:** "in `permissions.py` this class..." | Vague claims you can't back up |
| **Use a measured number** if you have one | "Pretty fast" or "a few minutes" |
| Say "**I don't know, but I'd check X first**" when you don't | Bluffing. Examiners see through it |
| **Own the weak spot:** "That's a real risk. I accepted it because..." | Getting defensive |
| Offer an **alternative** when asked "why not Y?" and compare honestly | Claiming Y is bad |

### Know your own code

Be ready to open **any file** and explain what it does and why it's written that way. If you used an AI assistant or copied a snippet, that's fine, but you need to understand it. "I don't know what that does" about code you submitted costs you the ownership criterion, whatever the code does. A good rehearsal: pick five random files in your repository and explain each one aloud in thirty seconds.

## 9. Rehearse

1. **Draw the diagram from memory** on paper. Compare it with the real one.
2. **Explain one request** end to end, out loud, in under two minutes.
3. **Ask a friend to question you.** Give them the question bank and your written defence, and ask them to push on the answers that sound weakest.
4. **Time yourself.** Ten minutes of questions passes quickly, so crisp answers let you cover more.

## Common weak defences

| Weak | Better |
|---|---|
| "I used a VPS because it's cheap" | "A VPS costs $X a month for 2 GB. A managed platform would cost about $Y for my four services. My traffic is under 20 requests per second, so the single server has headroom (measured)" |
| "There aren't really any weaknesses" | Three named, ranked, costed |
| "It would scale fine" | "The first thing to break is the Gunicorn workers at about 37 req/s. I measured X. The first fix is..." |
| "I followed the course" | The requirement that drove the choice |
| A diagram with boxes and no arrows | Flows labelled with what they carry |
| Numbers from the internet | Numbers from your own measurements and your dated price checks |

## Apply to your project

- [ ] An architecture diagram that matches the deployed system, in your README
- [ ] Each of the five decisions reduced to a single argument sentence
- [ ] At least three weaknesses named, ranked, and costed
- [ ] A failure table with **measured** recovery times
- [ ] Cost today and at 10 times
- [ ] Your answer to "what breaks first at 10 times the load?"
- [ ] `docs/defence.md` written from the template
- [ ] You've rehearsed with the question bank, and you can explain any file in your repository

## Key Takeaways

- **Tie every choice to a requirement** of your own project, and name the alternative you rejected.
- **Name your weaknesses before anyone asks.** A known and accepted risk is a strength.
- **Use your own numbers:** your measurements, your prices, your drills.
- **"I don't know, here's how I'd find out"** is a good answer. Bluffing isn't.
- **Understand every file you submit.**
- **The diagram must match reality.**

Next: the optional lesson on debugging production, then demo day.
