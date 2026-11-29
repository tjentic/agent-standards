---
name: machine-agnostic
description: Use when shipping a fix, setup step, secret, tool or anything else a run depends on, or when deciding whether a lesson belongs in agent memory, so the result works from a fresh clone on any machine.
---

# Machine-agnostic

Owns where a fix, a choice and anything else a run depends on may live.

## Agreed

- Everything works the same from a fresh clone on any machine, given the remote services the project uses,
  such as GitHub, package registries and its tracker. The repository and those services are the only record
  of a choice. Why: a GitHub App identity typed into a local file, user-level host settings and untracked
  per-checkout settings broke other machines and leaked into unrelated sessions. Source: TJ Agents
  `base:machine-agnostic`.
- A fix ships through the repository that owns the behavior: its code, configuration or installer, such as
  `install.sh` and `install.ps1`. Never make something work with a local tweak, such as hand-edited user
  settings, a file copied by hand, a variable set only in your shell or an agent memory entry, and never ask
  the user to make one. Why: a local tweak hides the defect from every other machine and disappears on the
  next clean install. Source: Tommy; TJentic `AGENTS.md`.
- Anything that must exist locally, such as tools, generated configuration, caches or a secret's local copy,
  is created by a scripted command its owner ships. Re-running the command on a new machine rebuilds it.
  Source: TJ Agents `base:machine-agnostic`.
- A secret's issuer is its source of truth. The owner's setup command enrols the local copy in the OS
  credential store and can enrol it again on another machine. Source: TJ Agents `base:machine-agnostic`.
- Agent memory holds only temporary notes: the state of work in progress, or a fact that will stop being
  true. A rule meant to last, such as a lesson that should change how every agent works, goes into the
  project's instructions or the publisher that owns the subject ([placement](../placement/SKILL.md)) when it is
  learned, never into memory. Why: agent memory belongs to one profile on one machine, so a rule kept there
  binds no other agent, machine or contributor. Source: Tommy, 2026-11-29.
- Plugins load only in a repository that selects them. [Project setup](../project-setup/SKILL.md) owns where a
  selection lives, including a personal one kept in the clone. Source: TJ Agents; Tommy, 2026-11-29.
- Verify a setup change from a fresh clone with a clean user profile, not in the checkout and profile where it
  was developed. Source: TJentic `AGENTS.md`.

```text
Problem: the hook needs Python 3.12 on PATH.
Local tweak: install it by hand and record the workaround in agent memory.
Fix: the installer installs or checks Python 3.12, so a fresh clone plus the installer works anywhere.
```

## Check

For a fix, setup step, secret or anything a run depends on, check that it ships through the repository and works from a fresh clone.
