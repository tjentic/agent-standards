# Agent standards

Apply these conventions to how a coding agent works in a project, whatever its
language. A project can select them independently of its coding agent.

The `agent` plugin lives in `plugins/agent/`. Each convention lives in full in
the skill that applies it, under `skills/conventions/`. A procedure that needs
judgement is a task, under `skills/tasks/`.

| Skill | What it covers |
| --- | --- |
| [`agent:solution-assessment`](plugins/agent/skills/conventions/solution-assessment/SKILL.md) | Surveying for a maintained library before writing general-purpose code |
| [`agent:machine-agnostic`](plugins/agent/skills/conventions/machine-agnostic/SKILL.md) | Shipping fixes and setup through the repository, never as local tweaks |
| [`agent:project-setup`](plugins/agent/skills/conventions/project-setup/SKILL.md) | Selecting a repository's standards and plugins, and where the selection lives |
| [`agent:instruction-files`](plugins/agent/skills/conventions/instruction-files/SKILL.md) | Pairing `AGENTS.md` and `CLAUDE.md` |
| [`agent:naming`](plugins/agent/skills/conventions/naming/SKILL.md) | Plain names for files, commands, flags, types and variables |

Run the `agent:lanes` task before each delegation of agent work, to choose its
capability lane. [Read the skill](plugins/agent/skills/tasks/lanes/SKILL.md).

Run the `agent:mistakes` task when the user points out a mistake, to find its
causes and route each fix. [Read the skill](plugins/agent/skills/tasks/mistakes/SKILL.md).
