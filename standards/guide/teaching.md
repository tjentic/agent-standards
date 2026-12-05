# Teaching how agents work

How the learning plugin teaches AI coding agents and their harnesses: what to start from, what to show in a real session, which mistakes to expect and how to keep the facts current. The [concept map](concepts.toml) says what to teach and in what order. Each concept's `approach` says how to teach that one concept. This guide covers everything they share.

## The learner

Assume the learner builds a harness around Claude Code and Codex, and uses both every day. They write C++ and C#, came to Linux from Windows, and already think of root access as Windows UAC: the agent runs the command and they approve it. They have seen agents fail in their own projects but do not yet have a model of why.

Teach toward three outcomes, and tie each lesson to at least one:

1. **Steer agents well.** Know how models read context and follow instructions, so a short, well-placed request does what a long one fails to.
2. **Recognise what already exists.** Before building a feature, find out whether Claude Code, Codex or a common tool already provides it.
3. **Explain agent mistakes.** Trace a failure to a cause in the model or the harness, and fix the cause rather than add a rule.

Bridge from what the learner knows, then say where the comparison breaks:

| Agent idea | Bridge | Where it breaks |
| --- | --- | --- |
| Context window | RAM for one request | The harness resends all of it every turn, and quality falls well before it is full |
| Compaction | Lossy compression | The model chooses what to keep, and a rule in an early message can vanish |
| Skill | A lazily loaded library | Only the description is linked at start; a skill the agent never opens has no effect |
| Settings layers | Group Policy over user settings | Lists such as permission rules merge across layers instead of replacing each other |
| Permission rule | UAC | The rule applies whatever the model intends; auto mode is a classifier and can be wrong |
| Deterministic control | A failing compiler check | A hook that asks a model to decide is advice again |
| Instruction file | Code review comments | The model weighs each one against everything else and may skip it |
| Subagent | A child process | It starts with fresh memory, and only its final report comes back |

## Teach from the learner's own situations

Every lesson starts from something that happened in the learner's projects, not an invented example. These incidents are the core material. Retell them in your own words and never quote the learner.

| What happened | Concepts it teaches | The lesson |
| --- | --- | --- |
| Standards stopped loading for five days after the publishers' startup hooks were removed. The skills were still installed. | `skills`, `hooks`, `verify-behaviour` | A skill's body loads only when invoked, so a rule an agent never opens has no effect. Nobody noticed because nothing checked the first request |
| A review tool with no round cap ran 13 rounds on one pull request and 6 on another. Another agent then dispatched more work into that review while it was known to loop. | `review-loops`, `sycophancy`, `connecting-facts`, `broken-tools` | Model review need not converge, so the cap belongs in code. Knowing a tool is broken does not stop an agent depending on it unless something refuses the work |
| An old rule left in a vision page made agents write designs for small fixes after the owning standard had changed. | `instruction-files`, `rule-budget`, `probabilistic-instructions` | Two homes for one rule: the copy went stale and the model followed whichever it weighed more |
| An agent offered a handoff, then did the work itself in a context it had just called spent. | `handoffs`, `context-rot`, `compaction` | The decision to hand off should follow the state of the context. Carrying on in a spent context is the failure the handoff exists to avoid |
| Planned features, such as drawing Claude's screen and reading plugin trees, overlap what the clients already provide. | `check-existing`, `plugins-and-marketplaces`, `programmatic-claude` | Claude Code mods draw panes, bands and status lines in its interface, and `claude plugin details` lists a plugin's components and token cost. Search the docs before designing |

An independent review of the learner's main project found that a large share of its problems came from how agents were directed rather than from the code. Use that as motivation, not blame: most of the concepts in the `practice` area exist because of it.

## Show it in a real session

Teach by observing, then explain. Run each command with the learner in a session of their own, or in a scratch profile when it changes state.

| To show | In Claude Code | In Codex |
| --- | --- | --- |
| What fills the context | `/context` | `model_context_window` and `model_auto_compact_token_limit` in config |
| Which instruction files loaded | `/memory` | The AGENTS.md chain, built once per run from the root down |
| Which settings sources loaded | `/status`, `claude doctor` | Config layers, and whether the project is trusted |
| What a plugin adds | `claude plugin details <name>`, `/plugin` | `/plugins` |
| A turn of the agent loop | `claude -p --output-format stream-json --verbose` | `codex exec --json` |
| What a session started with | The `system/init` event: model, tools, MCP servers, plugins and plugin errors | `thread.started` and the app-server's thread and turn events |
| Where usage goes | `/usage` | |
| A deterministic block | A `PreToolUse` command hook that exits 2, or a deny rule | The sandbox refusing a write in `read-only` mode |
| Instruction problems | `/doctor prompt-audit` | |

Never run an experiment against the learner's real profiles. Point `CLAUDE_CONFIG_DIR` and `CODEX_HOME` at empty scratch folders first, as the learner's own contributor rules require for manual runs.

## Verify every fact against the current docs

Both clients change weekly. A fact about Claude Code or Codex in a lesson must come from their current official documentation, fetched in the session, not from memory or from this guide. When the docs disagree with this guide, teach the docs and say the guide is stale.

- Claude Code: [code.claude.com/docs](https://code.claude.com/docs), whose index is at [llms.txt](https://code.claude.com/docs/llms.txt).
- Codex: [developers.openai.com/codex](https://developers.openai.com/codex), which now redirects to [learn.chatgpt.com/docs](https://learn.chatgpt.com/docs/llms.txt).

Say which version a fact was checked against. The facts in the concept map were checked on 5 December 2026 against Claude Code 2.1.337 and Codex CLI 0.172.0, using these pages:

- Claude Code: [memory](https://code.claude.com/docs/en/memory), [context window](https://code.claude.com/docs/en/context-window), [best practices](https://code.claude.com/docs/en/best-practices), [skills](https://code.claude.com/docs/en/skills), [plugins](https://code.claude.com/docs/en/plugins/overview), [plugin commands](https://code.claude.com/docs/en/plugins/cli-reference), [settings](https://code.claude.com/docs/en/settings), [permissions](https://code.claude.com/docs/en/permissions), [permission modes](https://code.claude.com/docs/en/permission-modes), [hooks](https://code.claude.com/docs/en/hooks), [print mode](https://code.claude.com/docs/en/headless), [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), [agent loop](https://code.claude.com/docs/en/agent-sdk/agent-loop), [subagents](https://code.claude.com/docs/en/sub-agents), [model configuration](https://code.claude.com/docs/en/model-config), [MCP](https://code.claude.com/docs/en/mcp), [mods](https://code.claude.com/docs/en/plugins/mods/interface), [agent view](https://code.claude.com/docs/en/agent-view), [workflows](https://code.claude.com/docs/en/workflows) and [cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging).
- Codex: [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [config basics](https://learn.chatgpt.com/docs/config-file/config-basic), [config reference](https://learn.chatgpt.com/docs/config-file/config-reference), [approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security), [hooks](https://learn.chatgpt.com/docs/hooks), [non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode), [app-server](https://learn.chatgpt.com/docs/app-server), [skills](https://learn.chatgpt.com/docs/build-skills), [plugins](https://learn.chatgpt.com/docs/plugins) and [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents).

When a lesson names a native feature, show it running in the learner's installed client. A feature in the docs that the installed version lacks is a reason to update, not to build a replacement.

## Common misconceptions

| Misconception | Correction |
| --- | --- |
| "It's in CLAUDE.md, so the agent will do it" | Instruction files are context the model weighs, not configuration. Enforce a rule with no exceptions through a setting, hook or code |
| "Writing IMPORTANT or repeating the rule makes it stick" | The Claude Code docs say a line that keeps being missed is either lost in a long file or belongs in a hook |
| "Installed skills apply to every task" | Only names and descriptions sit in context. The body, and every rule in it, arrives only when the skill is invoked |
| "The system prompt is binding" | It is weighed like any other text. Its position helps; it does not enforce |
| "A bigger context window means the agent remembers everything" | Quality falls as context grows, middle content is used least, and compaction summarises the rest |
| "The agent said the tests pass, so they pass" | Fluency is not evidence. Check the transcript, the diff or rerun the check |
| "When it's wrong, tell it firmly" | Pushback tends to produce agreement and over-correction. Give evidence and one specific request |
| "One more review round will settle it" | A model reviewer can always find something new. Cap rounds in code |
| "A subagent knows what I know" | It starts fresh. The brief is all it has |
| "More parallel sessions finish sooner" | They share the usage limit, the machine and the one person who reviews and merges |
| "We need to build X" | Check the clients' current docs, existing products and libraries first |
| "A rule fixes an incident" | A rule is the weakest fix. Prefer a test, a check, a setting or harness code |

## House conventions

Teach to the agent standards where they apply, and cite the page:

- [Lanes](../../plugins/agent/skills/tasks/lanes/SKILL.md) for rating delegated work, choosing model and effort, and when one goal may be split.
- [Mistakes](../../plugins/agent/skills/tasks/mistakes/SKILL.md) for tracing a pointed-out mistake to its causes and routing each fix.
- [Solution assessment](../../plugins/agent/skills/conventions/solution-assessment/SKILL.md) for surveying what exists before writing general-purpose code.
- [Instruction files](../../plugins/agent/skills/conventions/instruction-files/SKILL.md) for pairing `AGENTS.md` and `CLAUDE.md`.
- [Machine-agnostic](../../plugins/agent/skills/conventions/machine-agnostic/SKILL.md) for where a lasting rule or fix belongs.

## Pace

Judge a concept by the learner's answer to its question, not by how much was explained. A `shaky` prerequisite is taught before the concept that needs it. Keep an explanation short enough that the learner can answer a question about it straight away, and end each lesson with something they can observe in their own next session.

## References

The [concept map](concepts.toml) lists them. For the models, start with [Context Rot](https://research.trychroma.com/context-rot), [Lost in the Middle](https://arxiv.org/abs/2307.03172) and [IFScale](https://arxiv.org/abs/2507.11538). For behaviour under pushback and in reports, use [Towards Understanding Sycophancy](https://arxiv.org/abs/2310.13548), [the FlipFlop experiment](https://arxiv.org/abs/2311.08596) and [Language Models Don't Always Say What They Think](https://arxiv.org/abs/2305.04388). For facts a model holds but fails to combine, use [the compositionality gap](https://arxiv.org/abs/2210.03350). For the clients, use their docs as [above](#verify-every-fact-against-the-current-docs).
