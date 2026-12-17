# Claude Code Skills for AWS — Reusable Slash Commands

![Claude Code](https://img.shields.io/badge/Claude_Code-5C4EE5?logo=anthropic&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![draw.io](https://img.shields.io/badge/draw.io-F08705?logo=diagramsdotnet&logoColor=white)

Reusable [Claude Code skills](https://code.claude.com/docs/en/skills) for AWS workflows. Each skill is a folder with a `SKILL.md` file of instructions that Claude loads automatically or on demand via `/skill-name`. The skills live in [`skills/`](../skills/) at the repo root.

> These skills follow the open [Agent Skills specification](https://agentskills.io/specification), which works across Claude Code, [Kiro](https://kiro.dev/docs/skills/), GitHub Copilot, Cursor, and other AI coding tools that support skill files.

---

## Available Skills

| Skill | Description | Invoke with |
|-------|-------------|-------------|
| [drawio](../skills/drawio/SKILL.md) | Generates professional AWS architecture diagrams in draw.io (`.drawio`) format with official AWS4 icons, color-coded data flows, region containers, and animated edges | `/drawio` |

---

## How to Install a Skill

### Option 1 — Copy to your Claude Code skills directory

Run from the root of your clone of this repo:

```bash
mkdir -p ~/.claude/skills
cp -R skills/drawio ~/.claude/skills/
```

The skill becomes available as `/drawio` in your next Claude Code session.

### Option 2 — If you cloned this repo as `~/.claude`

The skills are already in `~/.claude/skills/`. No extra steps needed.

### Option 3 — Use the same skill in Kiro

Kiro loads global skills from `~/.kiro/skills/<name>/`. Copy the folder, or link it with the loop in [Share Skills With Kiro](../README.md#optional--share-skills-with-kiro):

```bash
mkdir -p ~/.kiro/skills
cp -R skills/drawio ~/.kiro/skills/
```

---

### Option 4 — Install as a Claude Code plugin

See [PLUGIN.md](PLUGIN.md): add this repo as a plugin marketplace and install `drawio` with `claude plugin install`.

## How to Create Your Own Skills

1. Create a folder in `~/.claude/skills/` with a `SKILL.md` file inside
2. Add YAML frontmatter with `name` (same as the folder name) and `description` (Claude uses the description to decide when to auto-load the skill)
3. Write the prompt body with instructions

```markdown
---
name: my-skill
description: When to use this skill and what it does
---

Your instructions here.
```

You can also use the legacy format: a `.md` file directly in `~/.claude/commands/`. The filename becomes the slash command name (`drawio.md` -> `/drawio`).

See the [official Claude Code skills docs](https://code.claude.com/docs/en/skills) for the full reference.

---

## Contributing

Contributions are welcome! See [CONTRIBUTING](../CONTRIBUTING.md) for more information.

---

## Security

If you discover a potential security issue in this project, notify AWS/Amazon Security via the [vulnerability reporting page](http://aws.amazon.com/security/vulnerability-reporting/). Please do **not** create a public GitHub issue.

---

## License

This library is licensed under the MIT-0 License. See the [LICENSE](../LICENSE) file for details.
