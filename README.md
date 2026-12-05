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
    Layers[Other selected plugins]:::outside
    Repo[Where the project keeps designs]:::outside

    Skills -->|1 tells the agent the level, contents and procedure| Agent
    Layers -->|2 add floors, places and checklists| Agent
    Agent -->|3 states the level and writes any pages| Repo
    User -->|4 confirms a brief or full level<br>and accepts each page| Repo

    classDef inside fill:#1F6FEB,stroke:#0B3D91,color:#FFFFFF
    classDef outside fill:#F2CC60,stroke:#9A6700,color:#1F2328
```

| # | What moves |
| --- | --- |
| 1 | The client loads `design`'s skills into the agent's session |
| 2 | Another selected plugin may raise a floor or name where pages live, and a stack's `design-checklist` lists the decisions a design settles |
| 3 | The agent judges none, brief or full, and writes the requirements and the design where the project keeps them |
| 4 | Only the user confirms a brief or full level and accepts its pages, and TJentic records both where it runs. Level none needs no confirmation |

To start, select `design@tjentic` from the [tjentic marketplace](https://github.com/tjentic/marketplace) in both clients' project settings. Claude Code also installs it with `dev`, which depends on it; Codex installs no dependencies, so select it there yourself.

Then ask for any change: the agent states its level before the first edit, and `design:write` takes it from there.

## Using the skills

Each skill lives in full in its own folder. A convention is a rule set, and a task is a procedure that needs judgement. A project's own instructions take precedence, except that no requirements or design page lives under `docs/`, as [`design:levels`](plugins/design/skills/conventions/levels/SKILL.md) says.

| Skill | Kind | What it covers |
| --- | --- | --- |
| [`design:levels`](plugins/design/skills/conventions/levels/SKILL.md) | Convention | None, brief or full by what the change is and its blast radius; where the pages live; who chooses; acceptance; changing level |
| [`design:requirements`](plugins/design/skills/conventions/requirements/SKILL.md) | Convention | The what and why of a change, and the vision |
| [`design:approach`](plugins/design/skills/conventions/approach/SKILL.md) | Convention | The how: what a design contains at each level, its status, the docs each step updates, and freezing it once built |
| [`design:write`](plugins/design/skills/tasks/write/SKILL.md) | Task | The procedure from level to built, with research scaled by level |

## What is not here

- **Rules for one setting.** Floors, approvers and places that apply only to some projects, such as an employer's, belong in the plugin for that setting, and each stack's decisions in its own `design-checklist`.
- **Deterministic steps.** Recording a level or an acceptance, refusing code before acceptance and returning pull requests to draft are TJentic's, not an agent's to remember.

## Layout

This repository follows the [publisher layout](https://github.com/tjentic/plugin-template#how-a-publisher-is-laid-out). The `design` plugin lives at `plugins/design/`, with conventions in `skills/conventions/` and the task in `skills/tasks/`. Both plugin manifests list both folders. CI runs the plugin-template check on every change.

## Contributing

Follow the [plugin scope rule](https://github.com/tjentic/plugin-template/blob/main/plugins/template/skills/conventions/plugin-scope/SKILL.md) to decide whether something belongs here. Write each rule in full in its own skill, as [template:writing](https://github.com/tjentic/plugin-template/blob/main/plugins/template/skills/conventions/writing/SKILL.md) says, with its reason and source in the commit and pull request.
