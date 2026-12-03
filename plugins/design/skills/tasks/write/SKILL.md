---
name: write
description: Use to take a change from its level through requirements and design, independent review and the user's acceptance, then build it in steps that document what shipped.
---

# Write requirements and a design

Follow this procedure for every change before its first edit. `design:levels` owns the level and acceptance, `design:requirements` the what and why, and `design:approach` the how; this task owns the order of the work and who does what.

1. **Look for accepted designs.** Find accepted designs that decide any part of the change's approach and link each one. If they decide all of it and the change departs from none, propose level none, naming the designs it follows, and go to step 8 once it is confirmed. A change that departs from one follows the rule for a changed approach in `design:approach`.
2. **Propose the level** for the rest, as `design:levels` says, naming the factors and any floor that applies. Wait for the user to confirm it where the harness running the agent takes confirmations. At level none, go to step 8.
3. **Research to the level.** Read before writing: the background and the risks come from what the code does today.
   - **brief**: the code, docs, contributor instructions and existing designs for the area; a survey of existing libraries when the change adds general-purpose code; the checklist items the change touches.
   - **full**: everything a brief reads, then trace today's behaviour end to end, compare the options with prior art, survey packages as each stack checklist asks, read the incidents and the legacy code for the area, and list every dependent: consumers, subscribers, alerting and the readiness of what depends on the change.
4. **Write the requirements** as `design:requirements` says: the first half of the brief's page, or the full level's `requirements.md`. At a full level, hand the requirements to the user and wait for their acceptance before drafting the design.
5. **Write the design** as `design:approach` says, with status Proposed. Read the `design-checklist` convention of each plugin the repository selects and answer it as the level asks. Where the harness running the agent puts each selected convention in front of you, use that; otherwise find them in the session's skill list.
6. **Review it independently.** Ask a reviewer that didn't write it, such as another agent session, to read it against every convention the project selected, with those conventions as the main thing to check. The reviewer looks for options never considered, missed failure modes and rules the design breaks. Rate findings as `dev:review` does when the project selects `dev`, and fix them. A brief gets one pass, and a second only if the approach changed. A full design is reviewed on the most capable lane the project allows, and what changed is reviewed again.
7. **Hand it to the user.** Give the user the link and wait for their go, as `design:levels` says; only the user sets a status to Accepted.
8. **Build in steps.** Split the work into steps that each leave the project building and passing, each with its own acceptance cases taken from the design's tests, or stated in the pull request where the designs it follows have none that fit. Each pull request links each design the change follows or departs from and updates the docs for what it shipped.
9. **Keep it true.** When review or the build changes the approach, update the design first, as `design:approach` says, and wait for its acceptance again. When the work reveals a factor the level didn't count, stop and raise the level, as `design:levels` says.
10. **Mark it built.** The last step's pull request sets the design to Built with a link to the docs, as `design:approach` says.

## Check

For a change taken through this task, check that its level was confirmed before the first edit, or, where the harness takes no confirmations, that a level-none change met no objection, the research matched the level, a full level's requirements were accepted before its design was drafted, the design was reviewed by someone other than its author, and the user accepted it before any code beyond a spike. Check that each step named its acceptance cases and updated the docs, and that the last step marked the design built.
