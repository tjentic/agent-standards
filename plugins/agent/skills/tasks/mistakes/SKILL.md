---
name: mistakes
description: Use when answering the user pointing out a mistake in your work, such as "that's wrong" or "why did you", to find its causes, route each fix to its owner and correct the work.
---

# Mistakes

One mistake can have several causes. Find each, with evidence, before fixing.

- **Skill defect:** a loaded rule, read as written, led you there. Quote it.
- **Tool gap:** the tool running you could have prevented it.
- **Prompt wording:** the request invited the reading you took.
- **Agent error:** the rules and the prompt were clear, and you didn't follow them.
- **Something else:** name it.

An adequate rule needs no change; say so.

Route each fix by cause:

- **Skill defect:** fix it in its publisher now, through a subagent chosen with `agent:lanes` or a handoff if it is separate work, or defer it as a work item in the publisher's tracker.
- **Tool gap:** report it where the tool's owner tracks gaps, through its own reporting tool if it has one, otherwise as a work item in its tracker.
- **Prompt wording:** tell the user in one sentence what the wording invited and a better phrasing, and record it, paraphrased, where the user keeps prompting notes. Where there are none, give the note to the user in your reply and say it wasn't recorded.
- **Agent error:** say so plainly.
- **Something else:** name its owner and tell the user.

Report each cause with its evidence, then correct the work.

```text
Asked for PRs "reviewed by the standards and by the review command", the agent ran the command
and, beside it, the standards' review procedure that the command already runs.
Causes:
- Wording: two reviewers named. Better: "every PR gets the review command".
- Skill defect: "a review you ran yourself".
- Tool gap: the review command could refuse a second review of a reviewed head.
- Agent error: defended it when asked.
```
