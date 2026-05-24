# Skills

A public multi-skill repository for agent skills.

## Available skills

### systems-architect

Purpose-first whole-machine stewardship: understand what a codebase, product, workflow, runtime, or organization exists to produce, then improve the machinery, tooling, feedback loops, operability, and developer flow that let the whole system deliver that output.

Skill file: [`skills/systems-architect/SKILL.md`](./skills/systems-architect/SKILL.md)

## Install

List available skills:

```bash
npx skills add mcaneris/skills --list
```

Install a specific skill:

```bash
npx skills add mcaneris/skills --skill systems-architect
```

Install from a direct GitHub path:

```bash
npx skills add https://github.com/mcaneris/skills/tree/main/skills/systems-architect
```

Install from this local checkout while developing:

```bash
npx skills add /path/to/skills --list
npx skills add /path/to/skills --skill systems-architect -g -y
```

## Format

This repository uses the cross-agent `SKILL.md` format discovered by the Skills CLI and skills.sh:

```text
skills/<skill-name>/SKILL.md
```

Each skill is intentionally self-contained for publication unless it explicitly ships supporting files in its own directory.

Required frontmatter per skill:

```yaml
---
name: my-skill
description: What this skill does and when to use it
---
```

## License

MIT
