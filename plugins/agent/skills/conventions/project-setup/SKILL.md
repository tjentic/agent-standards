---
name: project-setup
description: Use before writing code in a new repository or a newly adopted language or stack, and whenever selecting, adding or proposing a plugin or standards selection for a repository.
---

# Project setup

Owns selecting a repository's standards and plugins: when to select them and where the selection lives.

- Select a repository's standards before writing code in it, and again when it adopts a new language or stack. Apply the shared catalog with plugin-template's `repo-standards apply`, start a new package with its language's generator, such as `new-rust-project`, and pass `repo-standards check` before writing code under the new selection.
- When the selection tool or a publisher is unavailable, report what is missing and hold the code until the conventions are available.
- Select plugins per repository only, so each loads only where its repository selects it. Commit a selection everyone working on the repository shares. Keep a personal one, such as a learning plugin in a shared or employer repository, in the clone's Git-excluded settings, such as the harness's per-clone settings folder under `.git/`, which every worktree of the clone shares.
- A harness may add `design` to every session itself, at the marketplace's pin; where it doesn't, the repository selects `design` like any other plugin.
- On a new machine, select a personal plugin again in its repository. It is the one choice [machine-agnostic](../machine-agnostic/SKILL.md) leaves outside the repository.

```text
A Python repository adds a Rust crate: run `repo-standards apply . --select rust --workflow`, generate the crate
with `new-rust-project`, pass `repo-standards check . --workflow`, then write the Rust code.
Learning in a shared repository: the clone's Git-excluded settings. In your own practice repository: commit it.
Instead of: a user-level install, user-wide configuration or a personal marketplace in every session.
```

## Check

Check that the selection was made in the repository, for it alone, before writing code.
