---
name: lanes
description: Choose a capability lane, with its model and effort, before delegating any piece of agent work to a subagent or another session, before splitting one goal across agents or pull requests, and when asked to assess work.
---

# Capability lanes

Rate the judgment the work needs now and pick the least capable lane that does it reliably, given its uncertainty, the cost of a wrong call and how the result is verified. Give the concrete reason. Rate each delegation when you make it. Accepted decisions stay settled, and importance alone never raises a lane.

- **L1:** consequential design, or an independent evaluation of one.
- **L2:** high-stakes diagnosis or review within an established approach.
- **L3:** investigating a bounded unknown, or an open local design choice.
- **L4:** building and verifying an agreed design, or ordinary review.
- **L5:** prescribed mechanical edits with a mechanical check.
- **L6:** clerical work: inventory, monitoring, copying.

Checking conformance to a settled design is L4. A handoff, commit or publish leaves the lane unchanged.

A structural change to code the project names as critical, adding, removing, renaming, moving or reshaping a module, type, error or public interface, is at least L3 unless the design or task already decides each part of the change, its shape and where it lives.

Take the model and effort from the lane table in the project's instructions or the tool running you, otherwise ask the user, and pass both on every delegation, including one from a subagent. A subagent keeps its lane; work at another lane goes to a new subagent.

Delegate related work that needs a fresh context to a subagent you can follow, and keep ownership of its result. Tell a delegated agent to stop everything it started in the background before it reports done. Hand a different goal to a separate session.

Do one goal as one piece, built by one agent in one pull request. Split it across agents or pull requests only when all three hold, and state each answer before splitting: (a) the parts change no file in common, and every interface between them is already merged or written in an accepted design, by name and signature; (b) the machine has a free core and memory for each part's build and tests, and the remaining usage covers each part's full run; (c) the time saved is more than each extra part adds: its own context, build, review loop and relayed interface changes. A dependency table shows order, not independence. Stacking removes waiting, not review. A part with its own work item is still part of the goal. Changes in separate repositories, and steps that must be merged or released before the next can start, are separate pull requests, and handing later steps to another lane is a handoff, not a split.

If a cheaper lane is unavailable, continue with the current one and say so. If a needed lane stronger than the current one is unavailable, say so and ask the user how to proceed, rather than carry on with a weaker model or effort.
