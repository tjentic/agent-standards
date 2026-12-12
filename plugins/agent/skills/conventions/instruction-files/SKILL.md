---
name: instruction-files
description: Use when creating, editing, reviewing, moving, renaming or deleting an AGENTS.md or CLAUDE.md file, or adding a rule to one.
---

# Agent instruction files

Owns how a repository gives Claude Code, Codex and other agents one set of instructions.

- `AGENTS.md` holds a directory's instructions. Its sibling `CLAUDE.md` contains only the import line `@AGENTS.md`. Create, move, rename or delete the two together.
- Use the import line rather than a symlink.
- Repair a lone file in the same change, first moving any distinct instructions from an existing `CLAUDE.md` into `AGENTS.md`.
- Keep in a project's files what every contributor's agent needs. [Machine-agnostic](../machine-agnostic/SKILL.md) says where anything else goes.

```text
server/AGENTS.md  the instructions for the code under server/
server/CLAUDE.md  @AGENTS.md
```

## Check

Check that each `AGENTS.md` has a sibling `CLAUDE.md` holding only `@AGENTS.md`.
