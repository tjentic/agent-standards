---
name: solution-assessment
description: Use before writing general-purpose code or a reusable tool, when choosing between existing code, a maintained library and writing it yourself, or when reviewing hand-written code that a library could replace.
---

# Solution assessment

Owns choosing between existing code, a maintained library or tool, and writing it yourself.

- Before writing general-purpose code, survey for a maintained library and use it. General-purpose code is anything another project would need unchanged: a type, trait or wrapper, a parser, encoder or conversion, an algorithm, or a reusable tool, service or mechanism. Check the repository's existing capabilities, then the language's package registry and established tools. Write it yourself only when the survey finds nothing that does the job the way the project needs, and say so in the change.
- Reinvented code is the cost to minimise, so a library's added dependency or a standard-library alternative that is merely adequate is not a reason to reject it.
- Compare candidates and prefer an actively maintained one, with a recent release and recent commits, and among those the one most depended on by other projects. Check the registry and repository rather than memory, say which facts you observed, read in source or found only documented, and name the candidates in the change description.
- A hand-written example in a convention does not override this rule: use the library and propose correcting the convention. In review, hand-written general-purpose code that a maintained library provides is a finding that names the library.
- A language's standards add its registry and how to declare and consume a package. Adopting a library means declaring it in the project's manifest and lockfile; a tool the machine needs arrives through the installer ([machine-agnostic](../machine-agnostic/SKILL.md)).
- A design the user prescribed is decided. An agent's unaccepted proposal is only an input. Routine edits and application business logic need no survey.
- Solve deterministic work with deterministic code: a script, fixture or dummy process.

```text
Need: a typed UUID for each entity.
Survey: crates.io lists newtype-uuid, maintained and widely depended on.
Change: use newtype-uuid and name what was compared, not a hand-written Id<T>.

Test the session-close watcher against `python -c "import time; time.sleep(600)"`, not a Claude session.
```

## Check

Before writing general-purpose code or a reusable tool, survey for a maintained library and name the candidates compared.
