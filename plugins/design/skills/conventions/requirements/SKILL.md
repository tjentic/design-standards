---
name: requirements
description: Use when writing or reviewing the what and why of a change or a product, a requirements page or a vision page.
---

# Requirements

Owns the words "requirements" and "design", what a requirements page and a vision contain, and the lifecycle of each. Which changes need requirements and where they live is `design:levels`; the how is `design:approach`.

### Terms

- Call the what and why **requirements** and the how **design**, in every document of ours; "PRD", "spec", "proposal" and "RFC" are not our words for either half.

### What requirements contain

- A requirements page covers each of these, in plain words.
  - **The problem**, with evidence: what breaks today, an incident or a measurement.
  - **Who it's for**: the users, readers or consumers affected.
  - **Goals**, as outcomes someone can observe.
  - **Non-goals**: what a reader might expect that is out.
  - **Constraints**, such as working without a harness, on Windows, or without network access.
  - **Done when**: acceptance checks a person can observe. The design's tests come from these.
  - **Blast radius and proposed level**, naming the factors in `design:levels`.
  - **Links**: the work item, the vision lines it serves, any document it answers, and incidents.
  - **Open questions**, each with someone who will answer it.
- Requirements stay at the level of what: modules, types, libraries and files belong to the design. A constraint that forces a choice, such as "must stay Python until the cutover", is stated as a constraint.
- At a full level, requirements fit on two pages. In a brief they are the first half of the one page, a few bullets under each part.

### The vision

- A product's standing what and why is its vision, the one living requirements document, at the repository root as `VISION.md` (not in `designs/` or `docs/`). It holds what the product is, who it's for, its principles, non-goals and who owns what, each standing decision with a dated source, and open questions with owners. How the product is built and the status of work live elsewhere.
- The vision changes only by its owner's dated decision, and it has no design status.

### Lifecycle

- A change's requirements are proposed, then accepted as `design:levels` says, then frozen with their design once it is built. They use the status words of `design:approach`.

```text
Problem: the status command prints only text, so the shell prompt parses it and breaks on every wording change.
Goals: a script reads the session state without parsing prose.
Non-goals: a stable schema for every field.
Done when: `mytool status --json | jq .state` prints the state; the text output is unchanged.
Level: brief (B2: scripts will depend on the format).
Design, not requirements: "Add a serde_json Serialize impl to SessionView".
```

## Check

For a requirements page, check that it covers each part above, names no module, type, library or file except as a stated constraint, and is accepted as `design:levels` says before its design is drafted at a full level. For a vision, check that it is the root `VISION.md`, holds no design status, build plan or step status, and dates each standing decision.
