# Final: Demo and architecture defence

**Goal:** the learner shows their product working and defends why it is built and hosted the way it is.
**Format:** about 10 minutes of demo and 10 minutes of questions, plus a written defence submitted before demo day. Each learner is questioned on **their own** project and decisions.

★ = must be **Meets** to pass.

## Part A: Demo

| # | Criterion | Not yet | Meets (evidence) | Exceeds |
|---|---|---|---|---|
| 1 ★ | **Live demo, two roles** | Demo fails, or only one role is shown. | One real flow for each of two different roles on the live URL, including the workflow moving through states. Recovery from a minor problem is calm. | Includes a deliberate failure and recovery (for example, health check detects it and the system rolls back). |
| 2 ★ | **Capabilities visible** | A capability can't be shown. | The demo makes visible: file upload to object storage, an async task running, and cached data being invalidated. | |
| 3 | **Communication** | Rambling, or the audience can't tell what the product is for. | A clear opening on the problem and users. Stays within time. | Tells the story of a trade-off the learner changed their mind on. |

## Part B: Written defence (submitted ahead)

Two to three pages. It must include an architecture diagram and must refer to the learner's own project, numbers and decision records.

| # | Criterion | Not yet | Meets (evidence) | Exceeds |
|---|---|---|---|---|
| 4 ★ | **Architecture diagram** | Missing, or doesn't match what's deployed. | Shows every component (browser, NGINX, Django, worker, Postgres, Redis, object storage, CI/CD) and how requests and data flow between them. Matches the real deployment. | Marks trust boundaries and what is public or private. |
| 5 ★ | **Choices tied to requirements** | Choices are justified by "it's popular" or "the course said so". | Each major choice (hosting, database, storage, auth, caching) is linked to a requirement of this project, with the alternatives and cost. | Costs shown at two scales (today and 10× the users). |
| 6 ★ | **Trade-offs and limits** | Presents the design as having no weaknesses. | Names at least three real weaknesses or risks of the current design (single server, backup gaps, shared secrets, no autoscaling) and what each would cost to fix. | Ranks them by impact and says which one would be fixed first and why. |
| 7 | **Failure modes** | Doesn't consider failure. | Describes what happens when the database, Redis, the worker or the server goes down, and how they would find out. | Gives measured recovery time or tested a failure. |
| 8 | **What would change at scale** | No answer. | Identifies the first thing that breaks as load grows, and the first change they would make, based on their own measurement. | Distinguishes a cheap fix from an architectural change. |

## Part C: Live questions

The examiner asks 4–6 questions on the learner's own project. Draw them from the list below, plus at least one drawn from something that looks suspicious or unusual in that learner's repo.

| # | Criterion | Not yet | Meets (evidence) | Exceeds |
|---|---|---|---|---|
| 9 ★ | **Ownership of the code** | Can't explain code or config they submitted. | Explains what a randomly chosen file, view, Compose service or workflow step does and why it's written that way. | Spots and explains a flaw in their own implementation without prompting. |
| 10 ★ | **Reasoning under questions** | Answers are memorised or evasive. | Gives a reasoned answer, or says what they'd check first when they don't know. | Offers an alternative design and compares it. |

### Question bank (adapt to the project)
- A user on one role guesses another role's URL. What stops them, and where is that enforced?
- Walk me through what happens between a request leaving the browser and the response arriving.
- The Celery worker crashes. What do users see, and what happens to the queued work?
- The cache serves stale data. How would you find out, and what would you change?
- Your server dies at 3am. How do you restore service, and how long does it take?
- Show me how you would roll back the last release.
- What does this cost per month today, and what drives that cost as you grow?
- Why this database hosting option and not the alternative you rejected?
- What is the most fragile part of this system?
- What would you do with another two weeks?

## Result
- ☐ Pass (all ★ Meets) ☐ Resubmit written defence by: ______ ☐ Re-demo on: ______
- Exceeds count: ____
- Notes per criterion:

## Final module outcome
| Outcome | Condition |
|---|---|
| **Pass** | Milestones 1, 2, 3 and the defence all passed (every ★ at Meets). |
| **Distinction** | Pass, plus at least six Exceeds across the four rubrics. |
| **Not yet** | Any ★ remains Not yet after resubmission. The instructor sets a plan for the gap. |
