---
name: machine-agnostic
description: Use when shipping a fix, setup step, secret, tool or anything else a run depends on, or when deciding where a rule or lesson goes, including agent memory or a user's global instruction file such as `~/AGENTS.md`, so the result works from a fresh clone on any machine and in every agent client the project supports.
---

# Machine-agnostic

Owns where a fix, a choice and anything else a run depends on may live.

- Make everything work the same from a fresh clone on any machine, given the remote services the project uses, such as GitHub, package registries and its tracker. The repository and those services are the only record of a choice; the user's global instruction files hold only facts about their machine.
- Ship every fix, yours or the user's, through the repository that owns the behavior: its code, configuration or installer, such as `install.sh` and `install.ps1`.
- Create anything that must exist locally, such as tools, generated configuration, caches or a secret's local copy, with a scripted command its owner ships, so re-running it on a new machine rebuilds it.
- Treat a secret's issuer as its source of truth. The owner's setup command enrols the local copy in the OS credential store and can enrol it again on another machine.
- Keep only temporary notes in agent memory: the state of work in progress, or a fact that will stop being true. Leave the user's global instruction files, such as `~/AGENTS.md`, `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`, to the user: they hold facts about that machine, such as its operating system or how to get administrator rights there. Put a lasting rule for how agents work, the user's personal ones included, such as a lesson that should change how every agent works, in the project's instructions or the publisher that owns the subject (`template:plugin-scope` says which) when it is learned: a rule that binds only this user, such as how terse replies are, goes in the user's personal publisher, so it follows them to every machine.
- Plugins load only in a repository that selects them; [project setup](../project-setup/SKILL.md) owns where a selection lives, including a personal one kept in the clone.
- Make anything agents use, such as a skill, script, tool or setup step, work in every agent client the project supports, such as Claude Code and Codex. Where a client can't support it, the tool says so when run there and the project records the gap.
- Verify a setup change from a fresh clone with a clean user profile.

```text
Problem: the hook needs Python 3.12 on PATH.
Instead of: installing it by hand and noting the workaround in agent memory, or a hand-edited setting or shell variable.
Fix: the installer installs or checks Python 3.12, so a fresh clone plus the installer works anywhere.
```

## Check

Check that it ships through the repository and works from a fresh clone in each supported client, and that every lasting rule for how agents work went into the project's instructions or its publisher.
