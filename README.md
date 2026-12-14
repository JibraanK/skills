# claude-skills

My skills for Claude Code. Each one lives in its own folder under `skills/`.

## Skills

| Skill | What it does |
|-------|--------------|
| [fresh-start-build](skills/fresh-start-build/SKILL.md) | Build a complex new project in stages: Claude interviews you and writes the spec, you iterate on clickable HTML mockups, then it builds piece by piece. If the build drifts too far, it starts over with what it learned. |

## Install

Clone the repo once, then copy the skills you want into `~/.claude/skills/`:

```bash
git clone https://github.com/JibraanK/claude-skills
```

```bash
cp -r claude-skills/skills/fresh-start-build ~/.claude/skills/
```

Then run `/<skill-name>` in Claude Code, for example `/fresh-start-build`.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md`, with `name` and `description` in its frontmatter.
2. Add a row to the table above.
