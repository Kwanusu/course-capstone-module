# Written Defence Template

Two to three pages, submitted before demo day. It is scored against Part B of [`rubrics/final-defence.md`](../rubrics/final-defence.md). Write it about **your** project, with your own numbers and your own decision records. A defence that could describe anyone's project scores badly.

Save it as `docs/defence.md` in your repository.

---

# Defence of the architecture: <your project name>

## 1. What it is and what it must do
Two or three sentences: who uses it and for what. Then the **requirements that shaped the design**, with numbers where you have them: users, requests per day, data size, how much data loss and downtime is acceptable, monthly budget.

## 2. Architecture diagram
Embed or link the diagram (Mermaid works in GitHub). It must show **every component**: browser, DNS, NGINX, Django/Gunicorn, the Celery worker, Postgres, Redis, object storage, the email provider, and CI/CD with the registry. Mark which parts are public and which are private. It must match what is actually deployed.

## 3. How a request flows
Walk one request through the diagram, for example: *a customer posts a reply*. Name each hop, and say where the async work leaves the request.

## 4. Key decisions
For each of the five decisions, give **one short paragraph**, in this shape, and link the full record:

> Because **<requirement>**, we chose **<option>** over **<alternative>**. We accept **<trade-off>**. It costs about **<amount per month>** (prices checked <date>). We would revisit it if **<trigger>**.

1. Authentication
2. Compute and hosting
3. Database hosting
4. File storage
5. The scaling or caching choice, with your before-and-after numbers

## 5. Cost
Monthly cost **today**, itemised. Then the estimated cost at **10 times** the usage, and which lines change.

## 6. Weaknesses and risks
Name **at least three** real weaknesses of the current design. For each: what could go wrong, how likely and how bad, what it would cost to fix, and whether you accept it. Then rank them, and say which you would fix first and why.

## 7. What happens when things fail
| Failure | What users see | How I find out | How I recover, and how long it takes |
|---|---|---|---|
| Database down | | | |
| Redis down | | | |
| Celery worker down | | | |
| The server is lost | | | |
| A bad release | | | |
| Disk full | | | |

Fill in your own, and use measured times where you have them (the restore drill, the rollback drill).

## 8. What changes at 10 times the load
The first thing that breaks, how you know (your own measurement), and the first change you would make. Say whether it is a cheap fix or an architectural change.

## 9. What I would do with two more weeks
Three items, in priority order, each with a reason.
