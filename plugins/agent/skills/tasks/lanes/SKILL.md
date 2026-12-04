---
name: lanes
description: Choose a capability lane, with its model and effort, before delegating any piece of agent work to a subagent or another session, and when asked to assess work.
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

A structural change to code the project names as critical, adding, removing, renaming, moving or reshaping a module, type, error or public interface, is at least L3 unless the design already decides its shape and place.

Take the model and effort from the harness's lane table, or ask the user, and pass both on every delegation, including one from a subagent. A subagent keeps its lane; work at another lane goes to a new subagent.

Delegate related work that needs a fresh context to a subagent you can follow, and keep ownership of its result. Tell a delegated agent to stop everything it started in the background before it reports done. A different goal goes to a separate session. Parts of your own goal go to subagents you coordinate, even when each part has its own work item: each works in its own worktree and may open its own pull request, and you ask the user any question one of them raises.

If the needed capability is unavailable, say so and continue with the current one.
