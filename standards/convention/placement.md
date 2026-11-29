# Standards placement

Owns where a new standard, skill or rule is published.

## Agreed

- A new standard goes into the existing publisher repository that owns its language or subject: language rules
  into that language's standards repository, agent behavior into agent-standards, review procedure into
  dev-standards and documentation rules into documentation-standards. Source: Tommy, 2026-11-29.
- A framework's conventions, such as SeaORM or Tauri, are a plugin inside its language's standards repository.
  Never create a repository for a standard. When no publisher owns the subject, propose where it fits and ask.
  Why: each publisher keeps one release history, CI and packaging, and a project selects only the plugins it
  uses. Source: Tommy, 2026-11-29.
- A rule only one project needs stays in that project's `AGENTS.md`. Source: TJentic migration plan.

```text
SeaORM entity and migration conventions -> a seaorm plugin in rust-standards, selected by projects using SeaORM.
Not a new seaorm-standards repository.
```
