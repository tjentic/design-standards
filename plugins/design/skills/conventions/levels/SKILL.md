---
name: levels
description: Use when starting any change, before its first edit, to choose whether it needs no design, a brief or a full design, and again whenever its level may change mid-work.
---

# Design levels

Owns how much requirements and design a change needs before code: the levels, the blast-radius factors, where their documents live, who chooses the level, floors, acceptance and changing level.

### Blast radius

Judge a change by what it is and by these factors:

- **B1 Reversibility**: does `git revert` alone undo it, with no data changed, nothing published and nothing sent?
- **B2 Dependents**: does anything outside the change's own code rely on what it changes, such as a command, flag, config key, file format, API, a convention every session loads, or another repository or team?
- **B3 Shared data**: does it write, migrate or delete data that others read, or that can't be rebuilt?
- **B4 Reach**: does it reach people or systems before a person reviews it, such as production, every session through a plugin pin, or other teams' CI?
- **B5 Control**: does it change who or what may do what, such as permissions, credentials, merge authority or a tool's gates?

### Levels

| Level | When | Documents | Accepted |
| --- | --- | --- | --- |
| **none** | Every story, task, bug and fix, whatever its design choices or blast radius, unless the user asks for a design or a floor requires one; and any other two-way door (B1 yes, B3 and B5 no) outside the brief and full rows, whoever depends on it (B2, B4): a typo, a docs fix, a test, a convention change, a new flag, an internal refactor covered by tests. | None: the work item's title states the change, and the level line gives a one-line reason. | Nothing to accept |
| **brief** | A new feature or a large refactor that is a two-way door (B1 yes, B3 and B5 no) and needs research into several reasonable approaches: a new subsystem, or a feature whose dependency or file format has several candidates. | One page, `designs/<change>.md`: the requirements, then the design | Once, the whole page |
| **full** | A new feature or larger with a critical or hard-to-undo decision (B1 no, B3 yes or B5 yes); a new product or crate structure; or several viable approaches with costly failure modes: a shared-database migration, a format others read across releases, a merge tool, removing a capability others use. | `designs/<change>/requirements.md`, then `designs/<change>/design.md` | The requirements first, then the design |

- Brief and full apply only to a new feature or larger: a feature, a new subsystem, a new product or crate structure, a large refactor. They apply to a story, task, bug or fix, whatever its blast radius, only where the user asks for a design or a floor requires one.
- Use exactly these three levels. A spike, research code in a scratch worktree at any stage, is never merged and is not a level.
- Put requirements and designs where the project says, in its agent settings or its contributor instructions, or where a selected plugin names; otherwise in the repository's `designs/` folder. In a wiki or other outside place, put each under the feature or area it changes, following that place's templates and statuses.

### Choosing the level

- A decision the user has stated or agreed in conversation needs no design; the work item or pull request records it.
- Judge the level yourself from the table, at or above every floor, and state it as [design:level-line](../level-line/SKILL.md) says.
- For a brief or full level, the user confirms or changes it. Where the project's instructions or a selected plugin provide a confirmation channel, such as a command or client feature, proposals and confirmations both go through it and only the user confirms. Without one, accepting the page confirms its level.
- A floor is a minimum level for a kind of work, set by a selected plugin, such as a personal or work one, or the project's settings. An accepted design that decides a change's whole approach meets its floor. The user may raise or lower the level for one change by saying so, at any time, through the confirmation channel where there is one. The user's word outranks the project's settings, and those outrank a plugin.

### Acceptance

- Before a brief or full design is first accepted, do only research, spikes and the documents; code follows acceptance.
- Only the user accepts a document, and only that acceptance sets Accepted. Where the confirmation channel records acceptance, its record names exactly the content accepted, and the page's status row mirrors it; otherwise acceptance is the user's explicit go.
- A requirements page or design whose requirements or approach change after acceptance returns to Proposed, and its pull request lists the change. Code that follows the change waits until the user accepts it again; other code goes on.

### Changing level

- When the work turns out to meet a higher level's row, stop and propose that level, naming what you found. Once it is confirmed, return to the first stage the new level needs that isn't accepted: a brief's requirements half becomes the full level's requirements page, accepted again on its own.
- Lower a level only with the user's confirmation; documents already accepted stay.
- A changed approach at the same level keeps the level and rewrites the design, as `design:approach` says.

```text
"Raising to full: the cache turns out to be data another repository reads across releases (B3)."
```

## Check

Check that the level was at or above every floor unless the user lowered it; that a brief no floor or user required was written only for a new feature or large refactor needing research into several approaches, that no story, task, bug or fix got a design neither the user nor a floor required, that a decision treated as agreed is recorded in the work item or pull request, that a first judgement of none was not asked about, and every brief or full level, raise and lowering was confirmed; that at brief or full, code beyond a spike followed acceptance; that a document changed after acceptance was accepted again before code that follows the change; and that work found to meet a higher level's row was dealt with before more code.
