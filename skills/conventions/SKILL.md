---
name: conventions
description: Use the project's selected agent conventions when choosing whether to build or adopt a solution, shipping a fix or setup change, setting up a project, selecting a plugin, placing a new standard, or editing agent instruction files.
---

# Apply the agent standards

Read the applicable conventions under `standards/convention/` in this package.
Respect the project's scope and explicit exceptions.

- Before writing general-purpose code or a reusable tool, survey for a maintained library and name the candidates compared. [Solution assessment](../../standards/convention/solution-assessment.md)
- For a fix, setup step, secret or anything a run depends on, check that it ships through the repository and works from a fresh clone. [Machine-agnostic](../../standards/convention/machine-agnostic.md)
- For a new repository, a newly adopted language or stack, or any plugin selection, select it in the repository before writing code, never for every repository. [Project setup](../../standards/convention/project-setup.md)
- For a new standard, skill or rule, choose the existing publisher that owns its subject. [Standards placement](../../standards/convention/placement.md)
- For an `AGENTS.md` or `CLAUDE.md` change, keep the pair together. [Agent instruction files](../../standards/convention/instruction-files.md)

To choose capability for delegated work, use [`agent:lanes`](../lanes/SKILL.md).
