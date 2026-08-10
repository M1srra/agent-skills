# agent-skills

Public agent skills, installable with the [skills](https://github.com/vercel-labs/skills) CLI (`npx skills`).

## Skills

| Skill | Description |
|---|---|
| [nixpacks-coolify](skills/nixpacks-coolify/SKILL.md) | Build, configure, and debug Coolify deployments that use the Nixpacks build pack — merge semantics (`"..."`), Node/pnpm detection, local plan reproduction, and fixes for common failures like exit 127. |

## Install

```bash
# all skills
npx skills add M1srra/agent-skills

# just one
npx skills add M1srra/agent-skills --skill nixpacks-coolify
```

## Layout

```text
skills/<name>/SKILL.md
```

Each skill follows the [Agent Skills specification](https://agentskills.io): YAML frontmatter with `name` and `description`, then the instructions.

## License

MIT
