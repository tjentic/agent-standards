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

```text
SeaORM entity and migration conventions -> a seaorm plugin in rust-standards, selected by projects using SeaORM.
Not a new seaorm-standards repository. C++ standards, which no publisher covers yet -> a new repository.
```

## Check

For a new standard, skill or rule, choose the existing publisher that owns its subject.
