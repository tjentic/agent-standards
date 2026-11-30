---
name: placement
description: Use when deciding which publisher repository, or which plugin inside one, a new standard, skill or rule belongs in.
---

# Standards placement

Owns where a new standard, skill or rule is published.

## Agreed

- A new standard goes into the existing publisher repository that owns its language or subject: language rules
  into that language's standards repository, agent behavior into agent-standards, review procedure into
  dev-standards and documentation rules into documentation-standards. Source: Tommy, 2026-11-29.
- A language's standards stay in that language's repository: a framework's conventions, such as SeaORM or
  Tauri, are a plugin inside it, never a repository of their own. A genuinely new subject, such as a language
  no publisher covers, gets a new repository. Why: each publisher keeps one release history, CI and packaging,
  and a project selects only the plugins it uses. Source: Tommy, 2026-11-29 ("all Rust standards stay in Rust
  ... if we need genuine new repos then yes add them").
- A rule only one project needs stays in that project's `AGENTS.md`. Source: TJentic migration plan.
- Deterministic behaviour is code, never a skill. When the right action is the same every time, such as
  stopping a process, merging a pull request or moving a pin, it belongs in the tool that owns it:
  TJentic for the agent's own working cycle, or a publisher's script for that publisher's checks. A skill
  holds only work that needs judgement, and may name the tool to use. Why: a skill only asks an agent to
  behave, and an agent that forgets it repeats the mistake; a tool behaves the same every time. Source:
  Tommy, 2026-11-30, after a rule about stopping processes was written as a skill.

```text
SeaORM entity and migration conventions -> a seaorm plugin in rust-standards, selected by projects using SeaORM.
Not a new seaorm-standards repository. C++ standards, which no publisher covers yet -> a new repository.
Rule found: never stop a process by a pattern that also matches your own shell.
Not: an agent:process-control skill.
Instead: TJ's process tool stops a process by the ID it recorded, and TJ launches clients with pattern
kills disallowed.
```

## Check

For a new standard, skill or rule, choose the existing publisher that owns its subject.
