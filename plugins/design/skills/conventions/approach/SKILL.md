---
name: approach
description: Use when writing or reviewing a design, the how of a change, or when checking its status, keeping it true while it is built and what happens to it and the docs once built.
---

# Design approach

Owns what a design contains at each level, its status words, following other accepted designs, keeping it true until built, the docs each step updates, and what happens to it once built. How much design a change needs, where it lives and when it is accepted is `design:levels`; the what and why is `design:requirements`; the procedure is `design:write`.

### What a design contains

- A full design covers each of these, in plain words, with a reason beside every part, rule and decision. The project's documentation convention owns the page layout.
  - **The boundary**: what is inside the change, what is outside it, and what it talks to.
  - **The plan**: the mechanism, with each rule and why it holds, in the present tense, as the system works once built.
  - **The decisions**: each marked decided or undecided, with the options considered, which was chosen, rejected or dropped and why, and what was given up.
  - **What could go wrong**: each risk and what is done about it, covering load on consumers, alerting, unknown subscribers, readiness of what depends on it, re-runs and partial failure, and writes that destroy good data.
  - **The tests**: the acceptance cases that show it works, each stated as something to observe and mapped to a "done when" line of the requirements.
  - **Running it**: prerequisites, the steps for each environment, their order and the rollback.
  - **The delivery**: the steps or pull requests and the state of each, each with its acceptance cases.
  - **The stack checklist answers**, as below.
  - **The open questions**, each with someone who will answer it.
  - **The status and the change log**: the status, a dated line for each change to the approach, then a closing line saying what was not verified and when the code was read. Review passes go in the pull request.
- The design links its requirements, which alone state the why.
- Scale the design to its level. A full design aims at ten pages or fewer; beyond that, split it into sub-designs. A brief is one page, aiming at 80 lines or fewer: a table of facts, the requirements, the approach, a decisions table only for real choices, the tests, and the risks if any, with a glossary or numbered sections only where the page needs them.
- Answer the design checklist of every plugin the repository selects, such as `rust:design-checklist`, in the design, not the requirements. A brief answers the items the change touches, one line each, and says "unchanged" for the rest in one line. A full design answers every item or says why it doesn't apply.

### Status

- A design's status is one of **Proposed**, **Accepted**, **Built**, **Superseded** or **Withdrawn**. Requirements use the same words. Where the harness running the agent records acceptance, the status row mirrors its record, and only the user's acceptance sets Accepted, as `design:levels` says.

### Following accepted designs

- Follow and link every accepted design that decides part of a change's approach. A change that departs from one follows the rule for a changed approach below. Judge what they leave undecided, with how it meets what they decide, by `design:levels`. A change that follows them, departs from none and needs no design for the rest needs no new design and no new go: build it.
- Every pull request links each design the change follows or departs from.

### Keeping it true

- Until the design is built, when the approach changes, including through review, update the design and its change log before the code. The pull request lists the change for the user's acceptance, as `design:levels` says.
- Each step's pull request updates the project's docs for what that step shipped, in the present tense, starting from the design's plan. The last step's pull request sets the design to Built with a link to those docs.

### Once it is built

- A built design is frozen except for a fixed broken link or typo. A later change to the approach gets a new design that names the one it supersedes, and the old one is marked Superseded.
- A design abandoned before it is built is marked Withdrawn, with a line saying why.

```text
Brief: designs/status-json.md. Facts, four requirement bullets, the approach in 20 lines, tests mapped to
"done when", "Rust checklist: error-handling: a new SerializeError variant; the rest unchanged."
Full, step 2 of 3 merges: it updates docs/sessions/README.md for what step 2 shipped. Status stays Accepted.
Step 3 merges: docs updated, status Built with a link to docs/sessions/README.md.
A built design needs a new retry policy: write designs/retry-backoff.md, which supersedes it.
```

## Check

For a design, check that it covers each part its level needs, links its requirements without repeating them, answers each selected plugin's checklist as its level says, and uses one of the five status words. Check that every pull request links each design it follows or departs from, that an approach change updated the design before the code, that each step's pull request updated the docs for what it shipped, and that a built design was changed only by a link or typo fix.
