---
name: requirements
description: Use when writing or reviewing the what and why of a change or a product, a vision page, or a requirements page that links a product owner's PRD.
---

# Requirements

Owns the words "requirements" and "design", what a requirements page and a vision contain, linking a product owner's PRD, and the lifecycle of each. Which changes need requirements and where they live is `design:levels`; the how is `design:approach`.

## Agreed

### Terms

- Call the what and why **requirements** and the how **design**. Never call ours a "PRD" or a "spec", and don't use "proposal" or "RFC" for either half. Why: "spec" means the what in some places and the how in others. A PRD belongs to a product owner, and a page an agent writes under that name at an employer reads as overriding theirs. "Proposal" and "RFC" cover both halves, and the split is the point. Source: Tommy, 2026-12-02; [Kiro specs](https://kiro.dev/docs/specs/) (`requirements.md` and `design.md`); [Spec Kit `specify`](https://github.com/github/spec-kit/blob/main/templates/commands/specify.md).

### What requirements contain

- A requirements page covers each of these, in plain words. Why: each part forces out one kind of gap before anyone designs. Source: Tommy, 2026-12-02.
  - **The problem**, with evidence: what breaks today, an incident or a measurement.
  - **Who it's for**: the users, readers or consumers affected.
  - **Goals**, as outcomes someone can observe.
  - **Non-goals**: what a reader might expect that is out.
  - **Constraints**, such as working without a harness, on Windows, or without committing to an employer's repository.
  - **Done when**: acceptance checks a person can observe. The design's tests come from these.
  - **Blast radius and proposed level**, naming the factors in `design:levels`.
  - **Links**: the work item, the vision lines it serves, a product owner's PRD, incidents.
  - **Open questions**, each with someone who will answer it.
- Requirements name no module, type, library or file. A constraint that forces a choice, such as "must stay Python until the cutover", is stated as a constraint. Why: the what is accepted before the how is designed, and a mechanism in the requirements decides the design before anyone reviewed it. Source: Tommy, 2026-12-02; [Spec Kit](https://github.com/github/spec-kit/blob/main/templates/commands/specify.md) ("No implementation details").
- At a full level, requirements fit on two pages. In a brief they are the first half of the one page, a few bullets under each part. Why: requirements are read and accepted in one sitting. Source: Tommy, 2026-12-02.

### At an employer

- A product owner's PRD stands in for the product requirements. Link it at the version you read, and never copy it. Our requirements page adds only what it leaves out: constraints, engineering non-goals and observable "done when" checks. Why: the PRD is the product owner's, and a copy drifts from it. Source: Tommy, 2026-12-02.

### The vision

- A product's standing what and why is its vision, the one living requirements document. It lives at the repository root as `VISION.md`, never in `designs/` and never under `docs/`. It holds what the product is, who it's for, its principles, non-goals and who owns what, each standing decision with a dated source, and open questions with owners. It never holds how the product is built or the status of work. Why: a vision is never built, so it can't be frozen like a design, and `docs/` holds only what is true now. A root file is found first. Source: Tommy, 2026-12-02.
- The vision changes only by its owner's dated decision, and it has no design status. At an employer, link the product owner's vision or PRD instead. Why: the vision is the owner's standing intent, and a dated decision shows a reader which version of it a change answered. Source: Tommy, 2026-12-02.

### Lifecycle

- A change's requirements are proposed, then accepted as `design:levels` says, then frozen with their design once it is built. They use the status words of `design:approach`. Why: the requirements record why the change was made as it stood when decided. Source: Tommy, 2026-12-02.

```text
Problem: tj status prints only text, so the shell prompt parses it and breaks on every wording change.
Goals: a script reads the session state without parsing prose.
Non-goals: a stable schema for every field.
Done when: `tj status --json | jq .state` prints the state; the text output is unchanged.
Level: brief (B2: scripts will depend on the format).
Not: "Add a serde_json Serialize impl to SessionView": that is design.
```

## Check

For a requirements page, check that it covers each part above, names no module, type, library or file except as a stated constraint, links a product owner's PRD instead of copying it, and is accepted as `design:levels` says before its design is drafted at a full level. For a vision, check that it is the root `VISION.md`, holds no design status, build plan or step status, and dates each standing decision.
