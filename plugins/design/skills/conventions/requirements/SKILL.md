---
name: requirements
description: Use when writing or reviewing the what and why of a change or a product, a requirements page or a vision page.
---

# Requirements

Owns the words "requirements" and "design", what a requirements page and a vision contain, and the lifecycle of each.

- Call the what and why **requirements** and the how **design** in every document, in place of "PRD", "spec", "proposal" or "RFC".
- A requirements page covers each of these, in plain words:
  - **The problem**, with evidence: what breaks today, an incident or a measurement.
  - **Who it's for**: the users, readers or consumers affected.
  - **Goals**, as outcomes someone can observe.
  - **Non-goals**: what a reader might expect that is out.
  - **Constraints**, such as working without a harness, on Windows, or offline.
  - **Done when**: acceptance checks a person can observe, from which the design's tests come.
  - **Blast radius and proposed level**, naming what the change is and the factors in `design:levels`.
  - **Links**: the work item, the vision lines it serves, any document it answers, and incidents.
  - **Open questions**, each with someone who will answer it.
- Keep requirements to the what: modules, types, libraries and files belong to the design, unless a constraint forces one, such as "must stay Python until the cutover".
- Fit a full level's requirements on two pages. A brief's are the first half of its page, a few bullets under each part.
- Requirements are proposed, accepted as `design:levels` says, then frozen with their design once it is built, using the status words of `design:approach`.

### The vision

- Keep a product's standing what and why in its vision, the one living requirements document, `VISION.md` at the repository root. It holds what the product is, who it's for, its principles, non-goals and who owns what, each standing decision with a dated source, and open questions with owners. How the product is built and the status of work live elsewhere.
- Change the vision only by its owner's dated decision. It has no design status.

```text
Problem: the status command prints only text, so the shell prompt parses it and breaks on every wording change.
Goals: a script reads the session state without parsing prose.
Non-goals: a stable schema for every field.
Done when: `mytool status --json | jq .state` prints the state; the text output is unchanged.
Level: brief (a new JSON output for the status command, with several reasonable formats, and scripts will depend on the one chosen, B2).
Design, not requirements: "Add a serde_json Serialize impl to SessionView".
```

## Check

Check that a requirements page covers each part and names no module, type, library or file except as a constraint, and that the vision is the root `VISION.md`, dates each standing decision and holds no design status or build plan.
