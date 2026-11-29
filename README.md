# Agent standards

Apply these conventions to how a coding agent works in a project, whatever its
language. A project can select them independently of its coding agent.

| Convention | What it covers |
| --- | --- |
| [Solution assessment](standards/convention/solution-assessment.md) | Surveying for a maintained library before writing general-purpose code |
| [Machine-agnostic](standards/convention/machine-agnostic.md) | Shipping fixes and setup through the repository, never as local tweaks |
| [Project setup](standards/convention/project-setup.md) | Selecting a repository's standards and plugins, and where the selection lives |
| [Standards placement](standards/convention/placement.md) | Which existing publisher a new standard belongs in |
| [Agent instruction files](standards/convention/instruction-files.md) | Pairing `AGENTS.md` and `CLAUDE.md` |

Use the optional `agent:lanes` skill to choose appropriate capability for a
piece of agent work. [Read the skill](skills/lanes/SKILL.md).

## Load the conventions in an agent session

Enable the `agent` plugin for the project to load the conventions on startup and
resume. The bundled `SessionStart` hooks read the Markdown from the installed
package using the packaged launcher and Python 3 on PATH. On Windows, Codex also
uses the `pythonw` executable supplied with Python. They send the files in
groups that fit the native hook output limit. In Codex, review the plugin hooks
when prompted or through `/hooks` before starting or resuming a session.

Use `agent:conventions` to find the convention for a task.
[Agent entry point](skills/conventions/SKILL.md)

## Updating plugin hooks

Edit the shared command registrations in `hooks/hooks.json`. The generated Codex
configuration and its Windows helper live together in `.codex-plugin/`. From
the `plugin-tools` checkout at the revision pinned in CI, run
`python bundle.py /path/to/this-plugin` and commit the generated bundle. CI
checks the launcher and both native manifests against that revision.
