---
name: write
description: Use when starting or resuming any change, to take it from its level through requirements, design, review and acceptance, then build it in steps that document what shipped.
---

# Write requirements and a design

Follow these steps for every change, before its first edit.

1. **Look for accepted designs** that decide any part of the change's approach, and link each. If they decide all of it and the change departs from none, state level none, naming them, as step 2 says, then go to step 8. A departure rewrites that design as `design:approach` says.
2. **Judge the level** for the rest as `design:levels` says, and state it as `design:level-line` says. At level none, go to step 8; at brief or full, wait for the user's confirmation through the confirmation channel where there is one, as `design:levels` says.
3. **Research to the level**, starting from what the code does today.
   - **brief**: the area's code, docs, contributor instructions and existing designs; the candidate approaches compared; a survey of existing libraries when the change adds general-purpose code; the checklist items the change touches.
   - **full**: all of that, then trace today's behaviour end to end, compare the options with prior art, survey packages as each stack checklist asks, read the area's incidents and legacy code, and list every dependent: consumers, subscribers, alerting and the readiness of what depends on the change.
4. **Write the requirements** as `design:requirements` says. At a full level, wait for the user to accept them before drafting the design.
5. **Write the design** as `design:approach` says, with status Proposed, answering the `design-checklist` convention of each selected plugin as the level asks. Take those conventions from a plugin or command the project provides where there is one, otherwise from the session's skill list.
6. **Review it independently.** A reviewer that didn't write it, such as another agent session, reads it with every convention the project selected as the main thing to check, looking for options never considered, missed failure modes and broken rules. Rate the findings as `dev:review` does when the project selects `dev`, and fix them, within `dev:review`'s round limit when the project selects `dev`. A brief gets one pass, and a second only if the approach changed. Review a full design on the most capable lane the project allows, and review what changed again. When the project's pull-request review gate reviews the design's pull request, that review is this independent review, and no separate passes run first, provided the gate reviews as this step describes, with every selected convention and, for a full design, the most capable lane. Otherwise run the passes first.
7. **Hand it to the user**: give the link and wait for their go, as `design:levels` says.
8. **Build in steps** that each leave the project building and passing, each with acceptance cases from the design's tests, or stated in the pull request where the designs it follows have none that fit. Each pull request links each design it follows and updates the docs as `design:approach` says. Steps are an order of work inside one pull request unless `dev:pull-requests`' split test holds, or without `dev` unless the user splits them. Where they are split, how the pull requests are split and based is the rule of `dev:pull-requests` when the project selects `dev`, and an integration branch is for when merging those pull requests into the default branch would ship a half-built replacement, or when the user reviews the work as a batch. Its cutover is the pull request that brings it to the default branch.
9. **Keep it true.** When review or the build changes the requirements or the approach, rewrite the page first so it states the current plan, and list the change in the pull request for the user's acceptance, as `design:levels` and `design:approach` say. When the work turns out to meet a higher level's row, stop and raise the level, as `design:levels` says.
10. **Delete it once built**: the pull request that completes the design deletes it and its requirements page, as `design:approach` says.

## Check

Check that the level was stated before the first edit; at brief or full, that the steps ran in order: research to the level, full requirements accepted before the design, an independent review before the hand-over, and the user's confirmation of the level and acceptance before code beyond a spike; and at every level, that the steps went into one pull request unless `dev:pull-requests`' split test held or the user split them, that each build step had its acceptance cases and docs (a step merging into an integration branch may leave its docs to the cutover), and the pull request that completed a design deleted it and its requirements page.
