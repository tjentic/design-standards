---
name: approach
description: Use when writing or reviewing a design, the how of a change, or when checking its status, keeping it true while it is built and what happens to it and the docs once built.
---

# Design approach

Owns what a design contains at each level, its status words, following accepted designs, keeping it true until built, the docs each step updates, and what happens to it once built.

### Contents

- A full design covers each of these in plain words, with a reason beside every part, rule and decision, laid out as the project's documentation convention says:
  - **The boundary**: what is inside the change, what is outside it, and what it talks to.
  - **The plan**: the mechanism, with each rule and why it holds, in the present tense, as the system works once built.
  - **The decisions**: each marked decided or undecided, with the options considered, which was chosen, rejected or dropped and why, and what was given up.
  - **What could go wrong**: each risk and what is done about it, covering load on consumers, alerting, unknown subscribers, readiness of what depends on it, re-runs and partial failure, and writes that destroy good data.
  - **The tests**: the acceptance cases, each something to observe, mapped to a "done when" line of the requirements.
  - **Running it**: prerequisites, the steps for each environment, their order and the rollback.
  - **The delivery**: the steps, and the pull requests only where `dev:pull-requests`' split test holds or the user splits it, each with its state, acceptance cases and what it needs, and each pull request its base branch.
  - **The checklist answers**, as below.
  - **The open questions**, each with someone who will answer it.
  - **The status and change log**: the status, a dated line for each change to the approach, and a closing line saying what was not verified and when the code was read. Review passes go in the pull request.
- Link the requirements, which alone state the why.
- Keep a full design to about ten pages, splitting a larger one into sub-designs. A brief is one page of about 80 lines: a table of facts, the requirements, the approach, a decisions table only for real choices, the tests and any risks, with a glossary or numbered sections only where it needs them.
- Answer, in the design, the design checklist of every plugin the repository selects, such as `rust:design-checklist`. A brief answers the items the change touches, one line each, and says "unchanged" for the rest in one line. A full design answers every item or says why it doesn't apply.

### Status

- A design's status, and its requirements', is one of **Proposed**, **Accepted**, **Built**, **Superseded** or **Withdrawn**. Only the user's acceptance sets Accepted, as `design:levels` says.

### Following accepted designs

- Follow and link every accepted design that decides part of the change's approach, and judge what they leave undecided by `design:levels`. A change that follows them, departs from none and needs no design for the rest is built without a new design or go. A departure follows the rule for a changed approach below.
- Link, in every pull request, each design the change follows or departs from.

### Keeping it true

- Until the design is built, when the approach changes, including through review, update the design and its change log before the code, and list the change in the pull request for the user's acceptance.
- Each step updates the project's docs for what it shipped, in the present tense, starting from the design's plan, in the pull request that holds the step. The pull request that completes the last step sets the design to Built, linking those docs: the cutover's, when the last step goes through an integration branch. Where a split lands pull requests in an integration branch, they may leave their docs, delivery state and status to the cutover pull request, which writes them and alone sets Built. A design counts as built only once the pull request that sets Built merges. A change to the approach is still made in the design first and accepted with its step's pull request, as `design:levels` says.

### Once built

- Change a built design only to fix a broken link or typo. A later change to the approach gets a new design naming the one it supersedes, which is marked Superseded.
- Mark a design abandoned before it is built Withdrawn, with a line saying why.

```text
Brief: "Rust checklist: error-handling: a new SerializeError variant; the rest unchanged."
For a split change, step 2 of 3 merges: it updates docs/sessions/README.md; the status stays Accepted.
Step 3 merges: status Built, linking docs/sessions/README.md.
```

## Check

Check that a design covers what its level needs, links its requirements without repeating them and has one of the five statuses; that each pull request links its designs and, unless it merges into an integration branch, updated the docs; that an integration branch's final pull request wrote what its steps left to it; that an approach change reached the design before the code; and that a built design changed only by a link or typo fix.
