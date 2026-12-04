---
name: instruction-files
description: Use when creating, moving, renaming, deleting or editing an AGENTS.md or CLAUDE.md file.
---

# Agent instruction files

Owns how a repository gives Claude Code, Codex and other agents one set of instructions.

- `AGENTS.md` holds a directory's instructions. Its sibling `CLAUDE.md` contains only the import line `@AGENTS.md`. Create, move, rename or delete the two together.
- Use the import line rather than a symlink.
- Repair a lone file in the same change, first moving any distinct instructions from an existing `CLAUDE.md` into `AGENTS.md`.
- Keep personal preferences in the user's own profile, which the user edits, and in a project's files what every contributor's agent needs. A rule for how agents work goes in the project's files or the publisher that owns it, as [machine-agnostic](../machine-agnostic/SKILL.md) says.

```text
tj/AGENTS.md     the instructions for the code under tj/
tj/CLAUDE.md     @AGENTS.md
```

## Check

Check that each `AGENTS.md` has a sibling `CLAUDE.md` holding only `@AGENTS.md`.
