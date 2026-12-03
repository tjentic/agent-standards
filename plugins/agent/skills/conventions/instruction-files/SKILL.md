---
name: instruction-files
description: Use when creating, moving, renaming, deleting or editing an AGENTS.md or CLAUDE.md file.
---

# Agent instruction files

Owns how a repository gives Claude Code, Codex and other agents one set of instructions.

- `AGENTS.md` holds a directory's instructions. Its sibling `CLAUDE.md` contains only the import line `@AGENTS.md`. Create, move, rename or delete the two together.
- Use the import file, not a symlink, so a Windows checkout without symlink support still imports it.
- When either file exists without the other, repair the pair in the same change, first moving any distinct instructions from an existing `CLAUDE.md` into `AGENTS.md`.
- Personal preferences live in the user's own profile; a project's agent files hold what every contributor's agent needs.

```text
tj/AGENTS.md     the instructions for the code under tj/
tj/CLAUDE.md     @AGENTS.md
```

## Check

For an `AGENTS.md` or `CLAUDE.md` change, keep the pair together.
