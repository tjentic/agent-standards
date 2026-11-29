# Agent standards

Apply these conventions to how a coding agent works in a project, whatever its
language. A project can select them independently of its coding agent.

Each convention lives in full in the skill that applies it.

| Skill | What it covers |
| --- | --- |
| [`agent:solution-assessment`](skills/solution-assessment/SKILL.md) | Surveying for a maintained library before writing general-purpose code |
| [`agent:machine-agnostic`](skills/machine-agnostic/SKILL.md) | Shipping fixes and setup through the repository, never as local tweaks |
| [`agent:project-setup`](skills/project-setup/SKILL.md) | Selecting a repository's standards and plugins, and where the selection lives |
| [`agent:placement`](skills/placement/SKILL.md) | Which existing publisher a new standard belongs in |
| [`agent:instruction-files`](skills/instruction-files/SKILL.md) | Pairing `AGENTS.md` and `CLAUDE.md` |
| [`agent:naming`](skills/naming/SKILL.md) | Plain names for files, commands, flags, types and variables |
| [`agent:process-control`](skills/process-control/SKILL.md) | Finding and stopping processes without killing your own shell |

Use the optional `agent:lanes` skill to choose appropriate capability for a
piece of agent work. [Read the skill](skills/lanes/SKILL.md).

## Load the conventions in an agent session

Enable the `agent` plugin for the project to load the conventions on startup and
resume. The bundled `SessionStart` hooks read the convention skills' text from
the installed package using the packaged launcher and Python 3 on PATH. On Windows, Codex also
uses the `pythonw` executable supplied with Python. They send the skills in
groups that fit the native hook output limit. In Codex, review the plugin hooks
when prompted or through `/hooks` before starting or resuming a session.

## Updating plugin hooks

Edit the shared command registrations in `hooks/hooks.json`. The generated Codex
configuration and its Windows helper live together in `.codex-plugin/`. From
the `plugin-tools` checkout at the revision pinned in CI, run
`python bundle.py /path/to/this-plugin` and commit the generated bundle. CI
checks the launcher and both native manifests against that revision.
