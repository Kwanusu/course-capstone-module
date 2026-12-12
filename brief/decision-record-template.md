# Decision Record Template

A decision record is a short written answer to: **what did we choose, why, and when would we change our mind?** You write five of them for your capstone (auth, compute/hosting, database hosting, file storage, and one scaling or caching choice). Keep each to one page, and judge every choice against **your project's** needs, not against what is popular.

Store them in your repository, for example `docs/decisions/0002-compute-hosting.md`.

```text
# <number>. <short title>

DATE:                 when you decided, and the date you checked prices
DECISION:             what we chose, in one sentence
REQUIREMENTS MET:     which needs of THIS project it satisfies (traffic, data, roles, files, budget)
ALTERNATIVES:         at least two other options, and why each was not chosen
TRADE-OFFS:           what we are giving up by choosing this
COST ASSUMPTIONS:     cost drivers, quantities, monthly estimate, and where each price came from
OPERATIONAL OWNER:    who is on the hook when it breaks (usually "me", and say what that involves)
REVIEW TRIGGER:       the evidence that would make us revisit this decision
```

## Rules for good records

- **Decisions before product names.** Write what the project needs first. Then say which option meets it.
- **Name real alternatives.** "Do nothing" and a straw man don't count. The option you rejected should be one a reasonable person might have picked.
- **Show your numbers.** Estimate quantities (requests, storage, transfer, memory) and show the arithmetic. A monthly figure with no assumptions behind it is a guess.
- **Copy prices, don't remember them.** Take unit prices from the provider's official pricing page, and record the **region, currency and date**. Prices change, and a record with no date can't be checked.
- **Include your own time.** Running something yourself costs hours. For a one-person team that is often the biggest cost.
- **State the review trigger.** "If we exceed 70% memory for a week", or "If a restore takes longer than 30 minutes". A decision with no trigger will be defended forever, and that's how outdated choices survive.
- **Be honest about the constraint.** If the capstone fixed part of the choice (for example, it requires a VPS), say so, and justify it for your project and explain what would make you move.

## Example (a different project, so you can see the shape)

```text
# 3. Database hosting: Postgres in a container with off-server backups

DATE:               2026-03-02 (prices checked 2026-03-02, region eu-west-1, USD)
DECISION:           Run PostgreSQL in the Compose stack on the VPS. Back up nightly with
                    pg_dump to a separate object-storage bucket. Test a restore weekly.
REQUIREMENTS MET:   ~300 bookings per month and ~2 GB of data in a year; one organiser can
                    tolerate losing up to 24 hours of data; budget under $15 per month in total.
ALTERNATIVES:       (a) Managed Postgres: automatic backups and failover, but about the same
                        again as the whole server, which this project's budget doesn't allow.
                    (b) SQLite: not allowed by the brief, and unsafe with several workers.
TRADE-OFFS:         I patch and monitor Postgres myself. A VPS failure means downtime until I
                    restore. No automatic failover. Up to 24 hours of data lost in the worst case.
COST ASSUMPTIONS:   Storage on the VPS disk (included). Backups: 2 GB x 30 daily copies = 60 GB
                    at the bucket's storage price, plus no egress unless restoring.
OPERATIONAL OWNER:  Me. About 1 hour per month for updates and the restore test.
REVIEW TRIGGER:     Data above 20 GB, a restore taking over 30 minutes, or the organiser asking
                    for under 1 hour of acceptable data loss.
```
