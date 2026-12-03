---
name: project-setup
description: Use before writing code in a new repository or a newly adopted language or stack, and whenever selecting, adding or proposing a plugin or standards selection for a repository.
---

# Project setup

Owns selecting a repository's standards and plugins: when to select them and where the selection lives.

## Agreed

- Select a repository's standards before writing code in it, and again when it adopts a new language or stack.
  Apply the shared catalog with `repo-standards apply` from plugin-template, start a new
  package with its language's project generator, such as `new-rust-project`, and pass `repo-standards check`
  before writing code under the new selection. Why: agents wrote files before the project adopted their stack,
  so the code missed the conventions it had to follow. Source: TJ Agents `base:project-setup`.
- When the selection tool or a publisher is unavailable, report the missing capability and hold the code
  rather than writing it without the conventions. Source: TJ Agents `base:project-setup`.
- A repository selects its own plugins, and they load only in that repository: a Rust project loads the Rust
  standards because its own files select them. A selection everyone working on the repository shares is
  committed with it. A personal one, such as a learning plugin in a repository other people share or in an
  employer's repository, lives in that clone's Git-excluded settings, such as the harness's per-clone settings folder under `.git/`, which
  every worktree of the clone shares. Never select a plugin for every repository, through a user-level
  install, user-wide configuration or a personal marketplace added to every session, and never propose one,
  even as an option. Why: a plugin installed for the user loaded a personal profile in employer repositories,
  and an agent later proposed a personal repository that would add its plugins to every session. Source: TJ
  Agents; Tommy, 2026-11-29 ("it should NEVER be a global local setup").
- The one plugin no repository chooses is `design`, the rules for requirements and design before code:
  a harness may add it to every session itself, at the marketplace's pin, with no setting to remove it.
  Where the harness doesn't, every repository selects it like any other plugin. Why: those rules must hold in every repository,
  and they failed exactly where nothing selected them. `design` is generic, so it carries nothing a project
  didn't choose. Source: Tommy, 2026-12-02.
- A personal selection stays in its clone, so a fresh clone does not have it: select it again in that
  repository on a new machine. It is the one choice [machine-agnostic](../machine-agnostic/SKILL.md) leaves outside the
  repository. Source: Tommy, 2026-11-29.

```text
An existing Python repository adds a Rust crate.
Run `repo-standards apply . --select rust --workflow`, generate the crate with `new-rust-project`,
pass `repo-standards check . --workflow`, then write the Rust code.

Learning in tjentic, which other contributors share: select it in the clone's Git-excluded settings.
Learning in your own Rust practice repository: commit it with the repository's other selections.
Not: a user-level install or a personal marketplace that loads learning in every repository.
```

## Check

For a new repository, a newly adopted language or stack, or any plugin selection, select it in the repository before writing code, never for every repository.
