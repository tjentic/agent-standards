---
name: machine-agnostic
description: Use when shipping a fix, setup step, secret, tool or anything else a run depends on, or when deciding whether a lesson belongs in agent memory, so the result works from a fresh clone on any machine and in every agent client the project supports.
---

# Machine-agnostic

Owns where a fix, a choice and anything else a run depends on may live.

- Everything works the same from a fresh clone on any machine, given the remote services the project uses, such as GitHub, package registries and its tracker. The repository and those services are the only record of a choice.
- A fix ships through the repository that owns the behavior: its code, configuration or installer, such as `install.sh` and `install.ps1`. A hand-edited user setting, a hand-copied file, a variable set only in your shell or an agent memory entry is not a fix, and neither you nor the user makes one.
- Anything that must exist locally, such as tools, generated configuration, caches or a secret's local copy, is created by a scripted command its owner ships; re-running it on a new machine rebuilds it.
- A secret's issuer is its source of truth. The owner's setup command enrols the local copy in the OS credential store and can enrol it again on another machine.
- Agent memory holds temporary notes: the state of work in progress, or a fact that will stop being true. A rule meant to last, such as a lesson that should change how every agent works, goes into the project's instructions or the publisher that owns the subject (`template:plugin-scope` says which) when it is learned.
- Plugins load only in a repository that selects them. [Project setup](../project-setup/SKILL.md) owns where a selection lives, including a personal one kept in the clone.
- Anything agents use, such as a skill, script, tool or setup step, works in every agent client the project supports, such as Claude Code and Codex. Where a client can't support it, the tool says so when run there and the project records the gap.
- Verify a setup change from a fresh clone with a clean user profile.

```text
Problem: the hook needs Python 3.12 on PATH.
Local tweak: install it by hand and record the workaround in agent memory.
Fix: the installer installs or checks Python 3.12, so a fresh clone plus the installer works anywhere.
```

## Check

For a fix, setup step, secret or anything a run depends on, check that it ships through the repository and works from a fresh clone in each supported client.
