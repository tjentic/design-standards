# Design standards

Decide how much requirements and design a change needs before code, then write, review and get them accepted, with the `design` plugin.

```mermaid
---
config:
  markdownAutoWrap: false
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    User([User]):::outside
    Agent([Agent]):::outside
    subgraph Pub[design-standards]
        Skills[The design plugin's conventions and task]:::inside
    end
    Layers[Layer plugins: personal, work, stack checklists]:::outside
    Repo[A repository's designs folder or a wiki]:::outside

    Skills -->|1 tells the agent the level, contents and procedure| Agent
    Layers -->|2 add floors, approvers and checklists| Agent
    Agent -->|3 proposes the level and writes the pages| Repo
    User -->|4 confirms the level and accepts each page| Repo

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

| # | What moves |
| --- | --- |
| 1 | The client loads `design`'s skills into the agent's session |
| 2 | A selected layer plugin raises the floor or names the approvers, and each stack's `design-checklist` lists the decisions a design settles |
| 3 | The agent proposes none, brief or full, and writes the requirements and the design where the project keeps them |
| 4 | Only the user confirms a level and accepts a page; TJentic records it where it runs |

To start, select `design@tjentic` from the [tjentic marketplace](https://github.com/tjentic/marketplace) in both clients' project settings. The `dev` plugin depends on it, so selecting `dev` installs it too.

Then ask for any change: the agent proposes its level before the first edit, and `design:write` takes it from there.

## Using the skills

Each skill lives in full in its own folder. A convention is a rule set, and a task is a procedure that needs judgement. A project's own instructions take precedence.

| Skill | Kind | What it covers |
| --- | --- | --- |
| [`design:levels`](plugins/design/skills/conventions/levels/SKILL.md) | Convention | None, brief or full by blast radius; where the pages live; who chooses; acceptance; changing level |
| [`design:requirements`](plugins/design/skills/conventions/requirements/SKILL.md) | Convention | The what and why, the vision, and linking a product owner's PRD |
| [`design:approach`](plugins/design/skills/conventions/approach/SKILL.md) | Convention | The how: what a design contains at each level, its status, the docs each step updates, and freezing it once built |
| [`design:write`](plugins/design/skills/tasks/write/SKILL.md) | Task | The procedure from level to built, with research scaled by level |

## What is not here

- **Layer rules.** Stricter floors, approvers and Confluence at an employer are `work:designs`; lighter personal defaults are `personal:designs`; each stack's decisions are its own `design-checklist`.
- **Deterministic steps.** Recording a level or an acceptance, refusing code before acceptance and returning pull requests to draft are TJentic's, not an agent's to remember.

## Layout

This repository follows the [publisher layout](https://github.com/tjentic/plugin-template#how-a-publisher-is-laid-out). The `design` plugin lives at `plugins/design/`, with conventions in `skills/conventions/` and the task in `skills/tasks/`. Both plugin manifests list both folders. CI runs the plugin-template check on every change.

## Contributing

Follow the [placement rule](https://github.com/tjentic/plugin-template/blob/main/plugins/template/skills/conventions/placement/SKILL.md) to decide whether something belongs here. Write each rule in full in its own skill, with its reason and its source.
