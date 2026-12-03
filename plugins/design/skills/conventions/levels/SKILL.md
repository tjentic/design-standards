---
name: levels
description: Use before the first edit of any change, to choose whether it needs no design, a brief or a full design, where its documents live, when they count as accepted, and when the level changes mid-work.
---

# Design levels

Owns how much requirements and design a change needs before code: the blast-radius test, the three levels, where their documents live, who chooses the level, floors, acceptance and changing level. What requirements contain is `design:requirements`, what a design contains is `design:approach`, and the procedure is `design:write`.

## Agreed

### The test: blast radius, not size

- Judge a change by these five factors, never by its size. Why: a one-line change to a migration can be a one-way door, and a 1,000-line internal refactor with tests is not. Source: Tommy, 2026-12-02; [Amazon 2015 letter to shareholders](https://www.sec.gov/Archives/edgar/data/1018724/000119312516530910/d168744dex991.htm) ("one-way doors").
  - **B1 Reversibility**: does `git revert` alone undo it, with nothing left behind: no data changed, nothing published, nothing sent?
  - **B2 Dependents**: does anything outside the change's own code rely on what it changes? For example a command, flag, config key, file format, API, a convention every session loads, or another repository or team.
  - **B3 Shared data**: does it write, migrate or delete data that others read, or that can't be rebuilt?
  - **B4 Reach**: does it reach people or systems before a person reviews it? For example production, every session through a plugin pin, or other teams' CI.
  - **B5 Control**: does it change who or what may do what? For example permissions, credentials, merge authority or a harness's gates.

### The three levels

| Level | When | Documents | Accepted |
| --- | --- | --- | --- |
| **none** | B1 yes, B2 to B5 no, and one obvious approach. A typo, a docs fix, a test, an internal refactor covered by tests, a bug whose cause and fix are clear. | None. The work item's title states the change, and the level proposal gives a one-line reason. | Confirming the level accepts the one-line statement |
| **brief** | A two-way door (B1 yes, B3 and B5 no) with B2 or B4 yes, or more than one reasonable approach. A new command or flag, a convention change in a publisher, a new module or dependency, a user-visible behaviour change. | One page, `designs/<change>.md`: the requirements, then the design | Once, the whole page |
| **full** | A one-way door: B1 no, B3 yes or B5 yes. Or a new product, subsystem or crate structure, or several viable approaches with costly failure modes. A shared-database migration, a published format others read across releases, a merge tool, removing a capability others use. | `designs/<change>/requirements.md`, then `designs/<change>/design.md` | The requirements first, then the design |

- Use exactly these three levels. Why: a fourth would split full by who approves, and the plugins a project selects already decide that. Each extra level is one more boundary to argue about. Source: Tommy, 2026-12-02.
- A full level keeps requirements and design in separate files. Why: each acceptance then binds to one file's exact content without parsing sections, and a brief needs only one acceptance. Source: Tommy, 2026-12-02.
- A spike is not a level. It is research code in a scratch worktree, allowed at any stage and never merged. Why: trying an approach is how a design finds its options, and nothing of it reaches anyone. Source: Tommy, 2026-12-02.

### Where documents live

- Requirements and designs live where the project says: in its settings for the harness running the agent, or in its contributor instructions. A selected plugin may name the place instead. Otherwise they go in the repository's `designs/` folder, and never under `docs/`. Why: `docs/` tells a reader how the project works now, and a proposal there reads as fact. A project keeps the say over where its designs live. Source: Tommy, 2026-12-01 and 2026-12-02; [TJ Agents `work:design`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/design/SKILL.md).
- A project that keeps designs elsewhere, such as a wiki, puts each under the feature or area it changes and follows that place's conventions for templates and statuses. Why: readers find a design beside the work it changes, in the form that place's readers expect. Source: Tommy, 2026-12-01.

### Who chooses

- The agent proposes the level before the first edit, naming the factors that decide it, in one line. The user confirms or changes it. Where the harness running the agent takes proposals and confirmations, both go through it, and the agent never confirms its own proposal. Without such a harness, a level-none change proceeds unless the user objects, and accepting a brief or full page confirms its level. Why: the user keeps the last say, and a question with no tool to answer it in is noise. Source: Tommy, 2026-12-02.
- A selected plugin or the project's settings may set a floor: a minimum level for a kind of work. The agent never proposes below a floor. The user may lower the level for one change by saying so, through the harness where it takes confirmations. The user's word wins over the project's settings, and the project's over a plugin. Why: how much can go wrong differs, and the person doing the work keeps the last say. Source: Tommy, 2026-12-01 and 2026-12-02.

### Acceptance

- No code is written for a brief or full change before its design is accepted, except a spike. Before that, research, spikes and the documents themselves are the only work. Why: the user's read is where gaps surface, and code written first anchors the design to it. Source: Tommy, 2026-12-02; [TJ Agents `company:design-first`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/design-first/SKILL.md).
- A document is accepted only by the user. Where the harness running the agent records acceptance, that record names exactly which content the user accepted, and a page's status row mirrors it. Without such a harness, acceptance is the user's explicit go. Never set a status to Accepted yourself. Why: any marker an agent can write can be forged, so a status row is not evidence. Source: Tommy, 2026-12-02.
- A change to accepted requirements returns them to Proposed until the user accepts them again. A change to an accepted design during the build is recorded in its change log and listed in the pull request, and the user accepts it with that pull request. Why: an acceptance covers the content the user read, and asking mid-build about how, not what, only stalls the work. Source: Tommy, 2026-12-02 and 2026-12-03; [TJ Agents `company:design-first`](https://github.com/tj-agents/company/blob/db2ceba8edfd88aeb3210fea50bed8a1685caa79/plugins/company/skills/design-first/SKILL.md) step 5.

### Changing level mid-work

- When the work finds new dependents or a one-way door, stop and propose the higher level, naming what you found. Once it is confirmed, the work returns to the first stage the new level needs that isn't accepted: a brief's requirements half becomes the full level's requirements page and is accepted again on its own. Why: the evidence that set the level has changed, and the user accepted less than the change now is. Source: Tommy, 2026-12-02.
- Lowering the level needs the user's confirmation. Documents already accepted stay. Why: the user confirmed the higher level, and an accepted page still records what was decided. Source: Tommy, 2026-12-02.
- A changed approach at the same level keeps the level and updates the design, as `design:approach` says. Why: the blast radius is unchanged, only the how. Source: Tommy, 2026-12-02.

```text
Request: fix a typo in the README. B1 yes, nothing else: "Level none: a docs fix, reverts cleanly."
Request: add a --json flag to the status command. Scripts will read it (B2): "Level brief: a new flag others will depend on."
  Write designs/status-json.md, requirements then design, and wait for the user's go.
Request: migrate the shared orders table. B3 yes: "Level full: a migration of data other services read."
  Write designs/orders-migration/requirements.md; once accepted, designs/orders-migration/design.md.
Mid-work: the "internal" refactor turns out to change a file format another repository reads.
  Stop: "Raising to brief: the cache format is read by tjshell (B2)."
```

## Check

Before the first edit, check that the level was proposed with the factors that decide it, sits at or above every floor, and was confirmed, or, where the harness takes no confirmations, that a level-none change met no objection. Check that no code for a brief or full change exists outside a spike before its design was accepted, that each document lives where the project's settings or `designs/` say and never under `docs/`, and that a document changed after acceptance was accepted again. When the work reveals a factor the level didn't count, check the level was raised before more code.
