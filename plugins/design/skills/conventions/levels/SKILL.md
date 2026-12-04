---
name: levels
description: Use before the first edit of any change, to choose whether it needs no design, a brief or a full design, where its documents live, when they count as accepted, and when the level changes mid-work.
---

# Design levels

Owns how much requirements and design a change needs before code: the blast-radius test, the levels, where their documents live, who chooses the level, floors, acceptance and changing level.

### Blast radius

Judge a change by these factors, not by its size:

- **B1 Reversibility**: does `git revert` alone undo it, with no data changed, nothing published and nothing sent?
- **B2 Dependents**: does anything outside the change's own code rely on what it changes, such as a command, flag, config key, file format, API, a convention every session loads, or another repository or team?
- **B3 Shared data**: does it write, migrate or delete data that others read, or that can't be rebuilt?
- **B4 Reach**: does it reach people or systems before a person reviews it, such as production, every session through a plugin pin, or other teams' CI?
- **B5 Control**: does it change who or what may do what, such as permissions, credentials, merge authority or a harness's gates?

### Levels

| Level | When | Documents | Accepted |
| --- | --- | --- | --- |
| **none** | Small or routine work whose approach is clear, even with B2 or B4 yes: a story, a task, a typo, a docs fix, a test, a bug whose cause and fix are clear, a convention change or new flag with one obvious approach, an internal refactor covered by tests. | None: the work item's title states the change, and the level line gives a one-line reason. | Nothing to accept |
| **brief** | A two-way door (B1 yes, B3 and B5 no) that is a new feature or product, a large refactor, or a decision big enough that the approach needs a page: a new subsystem, a new dependency others will build on, a user-visible behaviour change with several reasonable approaches. | One page, `designs/<change>.md`: the requirements, then the design | Once, the whole page |
| **full** | A critical or hard-to-undo decision (B1 no, B3 yes or B5 yes); a new product or crate structure; or several viable approaches with costly failure modes: a shared-database migration, a format others read across releases, a merge tool, removing a capability others use. | `designs/<change>/requirements.md`, then `designs/<change>/design.md` | The requirements first, then the design |

- Use exactly these three levels. A spike, research code in a scratch worktree at any stage, is never merged and is not a level.
- Put requirements and designs where the project says, in its settings for the harness running the agent or its contributor instructions, or where a selected plugin names; otherwise in the repository's `designs/` folder. In a wiki or other outside place, put each under the feature or area it changes, following that place's templates and statuses.

### Choosing the level

- Judge the level yourself and say it before the first edit, in one line naming the deciding factors, at or above every floor. Designs are for features and big, critical decisions, so lean to none; never ask the user whether they want a design, and never wait for or ask confirmation of level none.
- For a brief or full level, the user confirms or changes it. Where the harness running the agent takes proposals and confirmations, both go through it and only the user confirms. Without one, accepting the page confirms its level.
- A floor is a minimum level for a kind of work, set by a selected plugin, such as a personal or work one, or the project's settings. Which work needs a design depends on the floors selected. The user may lower the level for one change by saying so, through the harness where it takes confirmations. The user's word outranks the project's settings, and those outrank a plugin.

Source: Tommy, 1 Dec 2026 (tjentic/dev-standards#16, "A regular story whose implementation is clear needs no design"), restored 4 Dec 2026 after an agent wrote a brief for a small, settled convention.

### Acceptance

- Before a brief or full design is accepted, do only research, spikes and the documents; code follows acceptance.
- Only the user accepts a document, and only that acceptance sets Accepted. Where the harness records acceptance, its record names exactly the content accepted, and the page's status row mirrors it; otherwise acceptance is the user's explicit go.
- Changed accepted requirements return to Proposed until the user accepts them again. A change to an accepted design during the build goes in its change log and the pull request, and the user accepts it with that pull request.

### Changing level

- When the work finds new dependents or a one-way door, stop and propose the higher level, naming what you found. Once it is confirmed, return to the first stage the new level needs that isn't accepted: a brief's requirements half becomes the full level's requirements page, accepted again on its own.
- Lower a level only with the user's confirmation; documents already accepted stay.
- A changed approach at the same level keeps the level and updates the design, as `design:approach` says.

```text
"Level none: a README typo; reverts cleanly."
"Level none: a new --json flag; the approach is clear."
"Level brief: a new export feature with several reasonable approaches."
"Raising to brief: the cache format turns out to be read by another repository (B2)."
```

## Check

Check that the level was stated with its factors and at or above every floor, and that it was confirmed only where it is brief or full, never asked at none; that code beyond a spike followed acceptance; and that a document changed after acceptance, or a newly found factor, was dealt with before more code.
