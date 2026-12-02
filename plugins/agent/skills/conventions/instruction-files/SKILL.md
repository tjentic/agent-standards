---
name: instruction-files
description: Use when creating, moving, renaming, deleting or editing an AGENTS.md or CLAUDE.md file.
---

# Agent instruction files

Owns how a repository gives Claude Code, Codex and other agents one set of instructions.

## Agreed

- `AGENTS.md` holds a directory's instructions. Its sibling `CLAUDE.md` contains only the import line
  `@AGENTS.md`. Create, move, rename or delete the two together. Why: Codex and other agents read `AGENTS.md`
  and Claude Code reads `CLAUDE.md`, so one source keeps them from drifting. Source: TJ Agents
  `base:agent-files`; the TJentic and rust-standards layouts.
- Use the import file, not a symlink. Why: a Windows checkout without symlink support writes the link as a
  plain file holding its target path, which Claude reads as text instead of importing. Source: Git
  `core.symlinks` documentation.
- When either file exists without the other, repair the pair in the same change. First move any distinct
  instructions from an existing `CLAUDE.md` into `AGENTS.md`. Source: TJ Agents `base:agent-files`.
- Keep personal preferences out of a project's agent files; they belong in the user's own profile. Why: every
  contributor's agent loads the project's files. Source: TJ Agents, after personal agent wiring leaked into
  repositories its owner did not own.

```text
tj/AGENTS.md     the instructions for the code under tj/
tj/CLAUDE.md     @AGENTS.md
```

## Check

For an `AGENTS.md` or `CLAUDE.md` change, keep the pair together.
