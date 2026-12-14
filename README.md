# fresh-start-build

A Claude Code skill for building complex new projects with agents, without one-shotting them from a prompt.

1. **Spec interview.** Claude asks you questions and writes `docs/SPEC.md`. You don't need a spec to start.
2. **Interactive HTML mockups.** Clickable mockups of the core flows and design, iterated until they feel right.
3. **Build piece by piece.** `docs/PLAN.md` splits the work into small slices, built and shown one at a time.
4. **Iterate.** What you learn goes back into the plan and spec.
5. **Restart if it drifts.** If the build diverges too much, throw it out and rebuild with what you learned.

Each stage waits for your sign-off before the next.

## Install

```bash
git clone https://github.com/JibraanK/fresh-start-build ~/.claude/skills/fresh-start-build
```

Then run `/fresh-start-build` in Claude Code, or just describe a big new project.
