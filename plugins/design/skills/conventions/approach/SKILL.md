---
name: approach
description: Use when writing, reviewing or updating a design, checking its status, or building or finishing code that follows an accepted design.
---

# Design approach

Owns what a design is and contains at each level, its status words, following accepted designs, changing it before it is built, the docs each step updates, and deleting it once built.

- A design is the plan of how a change will work, written before the build for the user to read and accept. Write it as a requirements page is written: plain prose and tables, in the present tense, as the system will work once built.
- State only the current plan. A design holds no change log, no list of designs it departs from and no reversed or superseded marks.

### Contents

- A full design covers each of these in plain words, with a reason beside every part, rule and decision, laid out as the project's documentation convention says:
  - **The boundary**: what is inside the change, what is outside it, and what it talks to.
  - **The plan**: the mechanism, with each rule and why it holds.
  - **The decisions**: each marked decided or undecided, with the options considered, the one chosen and why, and what was given up.
  - **What could go wrong**: each risk and what is done about it, covering load on consumers, alerting, unknown subscribers, readiness of what depends on it, re-runs and partial failure, and writes that destroy good data.
  - **The tests**: the acceptance cases, each something to observe, mapped to a "done when" line of the requirements.
  - **Running it**: prerequisites, the steps for each environment, their order and the rollback.
  - **The delivery**: the steps, and the pull requests only where `dev:pull-requests`' split test holds or the user splits it, each with its state, acceptance cases and what it needs, and each pull request its base branch.
  - **The checklist answers**, as below.
  - **The open questions**, each with someone who will answer it.
  - **The status**, and a closing line saying what was not verified and when the code was read. Review passes go in the pull request.
- Link the requirements, which alone state the why.
- Keep a full design to about ten pages, splitting a larger one into sub-designs. A brief is one page of about 80 lines: a table of facts, the requirements, the approach, a decisions table only for real choices, the tests and any risks, with a glossary or numbered sections only where it needs them.
- Answer, in the design, the design checklist of every plugin the repository selects, such as `rust:design-checklist`. A brief answers the items the change touches, one line each, and says "unchanged" for the rest in one line. A full design answers every item or says why it doesn't apply.

### Status

- A design's status, and its requirements', is **Proposed** until the user accepts it, then **Accepted**. Only the user's acceptance sets Accepted, as `design:levels` says.

### Following accepted designs

- Follow and link every accepted design that decides part of the change's approach, and judge what they leave undecided by `design:levels`. A change that follows them and needs no design for the rest is built without a new design or go.
- Link, in every pull request, each design the change follows, at a commit, or at its version where it lives outside the repository.

### Changing the plan

- When the approach changes before the design is built, including through review or a change that departs from it, rewrite the design so it states the current plan, before the code, and list the change in the pull request for the user's acceptance, as `design:levels` says.

### Once built

- Each step, in the pull request that holds it, updates the design's delivery state, where it records one, and the project's docs for what it shipped, in the present tense, starting from the design's plan. Where a split lands pull requests in an integration branch, they may leave their docs and delivery state to the cutover pull request.
- The pull request that completes the last step, or the cutover's when the last step goes through an integration branch, deletes the design and its requirements page once the docs state how it works, how to run and roll it back, and any why their reader needs. It removes every link to them in the repository, repointing a citation that must stay, such as a vision decision's source, to a commit on the default branch. A requirements page that sub-designs share goes with the last of them to be built or abandoned.
- A design counts as built once that pull request merges. A change to the requirements or approach before then restores and rewrites the page for acceptance as `design:levels` says.
- Delete a requirements page or design abandoned before it is built, and its links as above.
- In a wiki or other outside place, retire a built or abandoned page as that place's rules say instead of deleting it, marking it retired where they say nothing.
- Give a later change to what was built its own design where its level needs one, starting from the docs.
- Start from the docs, not from a retired page or one still marked Built, Superseded or Withdrawn. In the repository, delete the latter as a built or abandoned page is deleted above.

```text
Brief: "Rust checklist: error-handling: a new SerializeError variant; the rest unchanged."
For a split change, step 2 of 3 merges: it updates docs/sessions/README.md; the design stays Accepted.
Step 3 merges: docs/sessions/README.md says how sessions work, and designs/sessions.md is deleted.
```

## Check

Check that a design covers what its level needs, states only the current plan with no change log or record of earlier approaches, links its requirements without repeating them and is Proposed or Accepted; that each pull request links the designs it follows and, unless it merges into an integration branch, updated the docs; that an integration branch's final pull request wrote what its steps left to it; that an approach change reached the design before the code; and that the pull request completing a design deleted it, its links and any requirements page no unbuilt sub-design uses, or retired it where it lives outside the repository.
