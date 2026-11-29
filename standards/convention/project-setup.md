# Project setup

Owns selecting a repository's standards when it is created or adopts a language or stack.

## Agreed

- Select a repository's standards before writing code in it, and again when it adopts a new language or stack.
  Apply the shared catalog with `repo-standards apply` from plugin-template (`template:new-repo`), start a new
  package with its language's project generator, such as `new-rust-project`, and pass `repo-standards check`
  before writing code under the new selection. Why: agents wrote files before the project adopted their stack,
  so the code missed the conventions it had to follow. Source: TJ Agents `base:project-setup`.
- When the selection tool or a publisher is unavailable, report the missing capability and hold the code
  rather than writing it without the conventions. Source: TJ Agents `base:project-setup`.

```text
An existing Python repository adds a Rust crate.
Run `repo-standards apply . --select rust --workflow`, generate the crate with `new-rust-project`,
pass `repo-standards check . --workflow`, then write the Rust code.
```
