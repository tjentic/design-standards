# Working on design standards

Read [README.md](README.md).

`design` owns how requirements and designs are written before code, at any project and any employer. It is meant to load in every session of every repository, so keep its text short and generic: it names no employer, product manager or wiki. What a layer adds, such as stricter floors at an employer, belongs in that layer's publisher, such as `work`.

Write each convention in full in the skill that applies it, `plugins/design/skills/conventions/<name>/SKILL.md`. A procedure that needs judgement goes in `skills/tasks/<name>/`. Frontmatter holds only `name`, `description` and, for a short rule every session needs, `metadata: {always-on: true}`, and `name` equals the folder. Write each rule as [template:writing](https://github.com/tommystandards/plugin-template/blob/main/plugins/template/skills/conventions/writing/SKILL.md) says. A deterministic step, such as recording an acceptance or returning a pull request to draft, is not a skill: it is TJentic's, so list it as a gap instead of writing it.

CI runs the plugin-template check. To run it locally, check out [plugin-template](https://github.com/tommystandards/plugin-template) at the commit pinned in `.github/workflows/skills.yml` and run:

```sh
uv run --locked python plugins/template/skills/tasks/new-skill/scripts/check_skills.py /path/to/design-standards --select agent --select dev --select documentation --select github --select template
```

## Merging

Until TJentic merges pull requests itself, agents merge their own once the required checks pass: merge the exact head that passed (`gh pr merge <number> --merge --match-head-commit <sha>`), and delete the branch only after the pull request shows `MERGED`. The grant itself is `merge = "agents"` in `.tjentic/config.toml`. Remove this section once TJentic reads that file. Source: Tommy, 2026-12-02.
