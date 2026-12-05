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
Problem: reports can only be read in the tool, so analysts retype them into spreadsheets.
Goals: an analyst opens a report in their own tools without retyping it.
Non-goals: importing edited reports back.
Done when: `mytool export report-1` writes a file that opens in a spreadsheet with every column intact.
Level: brief (a new export feature with several candidate file formats to research; reverts cleanly, B1).
Design, not requirements: "Add a csv crate and an Exporter trait".
```

## Check

Check that a requirements page covers each part and names no module, type, library or file except as a constraint, and that the vision is the root `VISION.md`, dates each standing decision and holds no design status or build plan.
