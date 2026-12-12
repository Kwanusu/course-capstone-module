---
title: Where Should Your Project Run?
---

# Where Should Your Project Run?

Your project works on your laptop. Now it needs a home on the internet, and "where" is a decision with a cost, a workload and a maintenance burden attached. This lesson gives you a method for making it, and you write the result as **decision record #2** (compute and hosting).

## What the capstone fixes, and what you decide

The module deploys to **one VPS, running Docker Compose, behind NGINX**. That part is fixed, so that everyone learns the same skills and your instructor can help you debug them. What is yours to decide, and to justify for your project:

| Fixed by the capstone | Yours to decide |
|---|---|
| A single VPS running Docker Compose | The provider, region and size |
| NGINX in front, HTTPS on one domain | Whether you'd stay on this design as the project grows |
| Postgres and Redis | Where Postgres runs (lesson 4) |
| S3 or R2 for files | Which one, and the bucket's access model (lesson 4) |

So record #2 isn't "which of three options won". It is: **why a single VPS fits this project today, which alternative came closest, and what would make you move.**

## 1. Three ways to run the same application

| | A. Virtual server (VPS) | B. Managed application platform | C. Serverless |
|---|---|---|---|
| **What you rent** | A Linux machine | A place to push code or an image | Functions that run on demand |
| **You manage** | OS, Docker, firewall, patches, backups, restarts | Your app and its configuration | Your functions and their limits |
| **Provider manages** | Hardware and network | OS, scaling, TLS, deploys | Nearly everything below your code |
| **Cost shape** | Fixed monthly, used or not | Per service or per unit of capacity, usually higher per unit | Per request and duration, near zero when idle |
| **Control** | Total | Limited to what the platform allows | Limited to the runtime's rules |
| **Fits a Django + Celery + Postgres + Redis stack** | Naturally, since it's all containers on one box | Yes, but each part (web, worker, database, Redis) is usually a separate billed service | Awkward: long-running workers and persistent connections don't suit it |
| **What you learn** | The most (that's the point here) | Less about the underlying system | Less about this stack |

A VPS is the **cheapest and most educational** option for a project with steady, low traffic and a team of one. Its costs are that **you are the operations team**, and that the server is a single point of failure.

> **A starting heuristic.** Small team, predictable traffic, several long-running processes: a VPS. Many teams, spiky traffic, little operations skill: a managed platform. Rarely-used, bursty, stateless work: serverless. Your project will have parts of all three, and the decision is which one is *dominant*.

## 2. How big a server do you need?

Don't guess. Count your processes. A rough memory budget for the stack you built in week 1:

| Process | Typical memory |
|---|---|
| Operating system | 300 MB |
| PostgreSQL | 150 to 300 MB |
| Redis | 20 to 50 MB |
| Gunicorn (3 workers) | 3 x 80 to 150 MB |
| Celery worker (concurrency 2) | 150 to 250 MB |
| NGINX | 10 to 20 MB |
| **Total** | **roughly 1.2 to 1.8 GB** |

That tells you a **1 GB server is too tight** and **2 GB is the sensible minimum**. These are rough figures. Measure your own once the stack runs in containers (lesson 3):

```bash
docker stats --no-stream
```

Look at the `MEM USAGE` column under normal use, and again while you click around. Add headroom, since a process that is out of memory is killed with no warning.

### The connection arithmetic

Postgres allows a limited number of simultaneous connections (100 by default). Every Gunicorn worker may hold one, and so may every Celery process.

```
3 Gunicorn workers + 2 Celery processes + migrations/admin  =  ~6 connections
```

That's nowhere near 100, so you're safe on one server. But the same arithmetic is why, if you ever scale to many servers, connections become the limit before CPU does. Note the numbers in your record, because they're what makes "a single VPS is enough" a measured claim and not a feeling.

## 3. Cost drivers

The price of the server is only part of the cost. Think about each of these for your project:

- **The server itself**, running whether or not anyone uses it.
- **A static IP address**, which some providers charge for when it isn't attached.
- **Data transfer out** (egress). Many VPS plans include an allowance. Check yours.
- **Backups and snapshots**, which are often extra.
- **The domain name**, billed yearly.
- **Object storage** and **managed services** if you choose them (lesson 4).
- **Your own time.** A VPS costs hours for patching, backups and fixing it at the wrong moment. For a team of one, this is usually the biggest line, and the one most often left out.

### Estimating without remembering prices

Prices change, and we don't give them in this course. You do the work:

1. Write down your **quantities**: server size, GB stored, GB transferred per month, number of backups.
2. Open each provider's **official pricing page** and copy the unit prices.
3. Record the **region, currency and date** next to each.
4. Multiply, and add a line for your time.

An estimate like "about $X per month" with no quantities and no date can't be checked, and it will be wrong in six months.

## 4. Weighing the options for *your* project

Answer these in writing before you compare providers. They are your requirements:

1. **Traffic.** How many users, how many requests per day, and are there spikes (an event on sale, month-end)?
2. **Data.** How much, how fast does it grow, and how much loss can you accept? (Lesson 4 turns this into backup frequency.)
3. **Availability.** What happens if the site is down for an hour? A day? Who notices?
4. **Budget.** What's the monthly ceiling, and who pays?
5. **Your skills and time.** Can you patch, monitor and restore at 2 a.m.?
6. **Growth.** If usage grows 10 times, what breaks first?

Then evaluate **at least two alternatives** against them. Real candidates for most projects:

- **A larger VPS**, to see whether scaling up is simpler than scaling out.
- **A managed platform** for the web and worker, with a managed database.
- **A different VPS provider**, if price, region (latency to your users) or egress terms differ.

## 5. Write decision record #2

Use the [decision record template](../../brief/decision-record-template.md). Include:

- **Requirements** from section 4, with numbers where you have them.
- **The memory budget** (section 2) and what you measured.
- **At least two alternatives** and why you rejected each for this project.
- **A monthly cost estimate** with quantities, sources and the date.
- **Trade-offs:** at minimum the single point of failure and your time as the operations team.
- **A review trigger** such as "memory above 80% for a week", "more than one hour of downtime that mattered", or "traffic above N requests per day".

A short example, for a different project, is at the end of the template.

### Common weak records

| Weak | Why |
|---|---|
| "VPS because it is cheaper" | No numbers, no alternative priced. Cheaper than what, for how many users? |
| "AWS because it's industry standard" | A name is not a requirement |
| An alternative that was never real ("Heroku was too hard") | Name what specifically doesn't meet your need |
| No mention of your time | The cost most likely to bite you |
| No review trigger | Nothing would ever change the decision |

## Apply to your project

- [ ] Your six requirements (traffic, data, availability, budget, skills, growth) written down
- [ ] A memory budget for your stack, ready to compare with `docker stats` in lesson 3
- [ ] A provider shortlist, with the region you'll use and why
- [ ] Prices copied from official pages with the date, region and currency
- [ ] Decision record #2 drafted: two or more real alternatives, cost with quantities, a review trigger

## Key Takeaways

- **The capstone fixes the design** (one VPS, Compose, NGINX). **You justify it** for your project and say what would make you move.
- **Count your processes** to size the server. Don't guess. 2 GB is the realistic minimum for this stack.
- **Cost is more than the sticker price.** Include a static IP, backups, transfer, the domain and your own time.
- **Copy prices from official pages, with a date.** Never rely on remembered figures.
- **A good record names a real alternative and a review trigger.**

Next, you'll package your project into container images so it runs the same anywhere.
