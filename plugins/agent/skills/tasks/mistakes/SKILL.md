---
name: mistakes
description: Use when the user points out a mistake you made, to find its causes, route each fix to its owner and correct the work.
---

# Mistakes

One mistake can have several causes. Find each, with evidence, before fixing.

- **Skill defect:** a loaded rule, read as written, led you there. Quote it.
- **Harness gap:** TJ could have prevented it.
- **Prompt wording:** the request invited the reading you took.
- **Agent error:** none of the above.

An adequate rule needs no change; say so.

Route each fix by cause:

- **Skill defect:** fix it in its publisher now, through a subagent chosen with `agent:lanes`, or a handoff if it is separate work. Or defer it as a work item in the publisher's tracker.
- **Harness gap:** file it with TJ's `report` tool where TJ provides one, otherwise as a work item in TJentic's tracker.
- **Prompt wording:** tell the user in one sentence what the wording invited and a better phrasing. Where TJ provides it, record it with `tj note --habit "..." --better "..."`. Paraphrase; never quote the prompt, which may be confidential.
- **Agent error:** say so plainly.

Report each cause with its evidence, then correct the work.

```text
Asked for PRs "reviewed by standards and by TJ", the agent ran tj review and dev:review on every round.
Causes:
- Wording: two reviewers named. Better: "every PR gets tj review".
- Skill defect: "a dev:review you ran yourself".
- Harness gap: TJ could refuse a second review of a reviewed head.
- Agent error: defended it when asked.
```
