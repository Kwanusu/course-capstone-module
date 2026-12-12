# Rubrics

| File | When | Checks |
|---|---|---|
| [`milestone-1-build.md`](milestone-1-build.md) | End of week 1 (5.1) | Required capabilities 1–8 working locally with tests |
| [`milestone-2-deploy.md`](milestone-2-deploy.md) | End of week 2 (5.2) | Containerised, live on HTTPS, files in object storage |
| [`milestone-3-automate.md`](milestone-3-automate.md) | End of week 3 (5.3) | CI/CD with rollback, observability, decision records |
| [`final-defence.md`](final-defence.md) | Demo day | Demo and architecture defence |

## How to use them

**Every rubric is project-agnostic.** Each criterion is judged against the learner's own approved proposal (`brief/proposal-template.md`) and the required capabilities in `brief/capstone-brief.md`. Never mark down a project for lacking a feature that isn't in its proposal. Mark it down if it lacks something the proposal promised.

### Levels
| Level | Meaning |
|---|---|
| **Not yet** | Missing, broken, or can't be shown working. |
| **Meets** | Works as described, and the learner can show the evidence listed. |
| **Exceeds** | Meets, plus the extra described in the "Exceeds" column. Never required. |

### Rules
- **Core criteria** (marked ★) must all be **Meets** to pass the milestone. Anything **Not yet** can be fixed and resubmitted before the next milestone's check.
- Non-core criteria that are **Not yet** don't block a pass but should be written up as feedback.
- **Evidence beats claims.** Mark what you can see running, in the repo, or in the demo. A README sentence is not evidence.
- **Distinction** on the module: pass all four with every ★ at Meets, plus at least six **Exceeds** across the milestones and the defence.
- The learner's own work: if a learner can't explain code or config they submitted, mark the criterion **Not yet**, whatever the repo shows.

### Instructor tips
- Use a fresh clone and `docker compose up` for checks, not the learner's machine.
- Ask for each role to be demonstrated, not just the first one.
- Record notes per criterion. One line of evidence is enough.
