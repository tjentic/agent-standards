---
name: lanes
description: Choose a capability lane, with its model and effort, before delegating any piece of agent work to a subagent or another session, and when asked to assess work.
---

# Capability lanes

Assess the judgment required by the work being assigned now, and choose the least capability that can do it reliably, considering uncertainty, the consequences of a wrong decision, whether the input fits, and how the result can be verified. Explain the choice with a concrete reason. Assess each delegation with this skill when you make it. Accepted decisions are settled unless the assignment asks to reconsider them; project importance or the number of consumers alone does not raise the lane.

The lanes are relative capabilities, not model names or a required sequence:

- **L1:** consequential design, or an independent evaluation of a design, plan, or risk where a wrong judgment has similarly substantial consequences.
- **L2:** high-stakes diagnosis or review within an established approach.
- **L3:** investigation of a bounded unknown or an open local design choice, such as the open structure of critical code.
- **L4:** implementation and verification of an agreed design, or ordinary review.
- **L5:** prescribed mechanical edits with a mechanical check.
- **L6:** routine clerical work such as inventory, monitoring, or copying.

For example, an ordinary review after a cheaper model completes implementation may need L4. A new or reopened consequential design decision that genuinely needs deep reasoning may need L1; identify the decision and its consequence. These are alternatives based on the work, not consecutive phases. When the design and acceptance criteria are settled, checking conformance is ordinary verification. Handoffs, commits and publishing alone leave the lane unchanged.

Critical code is code the project's instructions name as critical. A change to the structure of critical code is L3 or a more capable lane, unless the design or assignment already decides each part of it, its shape and where it lives. A structural change adds, removes, renames, moves or reshapes a module, type, error or public interface, including adding or removing a field, a variant or a parameter of a public function; changing code inside existing functions, including private helpers, is not one. This floor only raises a lane: if the list rates the work L2 or L1, use that lane. All other work is rated by the list.

Delegate related work that needs a fresh context, such as an investigation or a fix you don't want filling the main conversation, to a subagent you can message and follow. Building something new and self-contained for the current goal, such as a new repository, also goes to a subagent, so the requesting conversation keeps its context for coordinating and review. Start a separate session, a handoff, only for truly separate work: a different item or goal.

Each item has one owning session, the one the harness running the agent has bound to it. Its work stays there, even when the user asks for a handoff: say so, and offer a subagent. Hand an item you own to another session only when your context is spent, through the harness's handoff command if it has one, marked as the owner's successor, then stop working on it.

The model and effort for a lane come from the harness's lane table, if it has one; otherwise ask the user. Pass both on the delegation.

A subagent keeps the lane it was started on. Work rated at a different lane goes to a new subagent on that lane's model and effort, even when continuing the old one would save a briefing.

Every delegation goes through the host's own delegation tool and gets an assessment and that lane's model and effort, including a further delegation from a subagent.

Recommend a capability suited to the user's available native delegation. Give delegated work a clear scope and expected result; the parent retains ownership and reconciles the result. Reassess when the required judgment changes. If delegation or a cheaper capability is unavailable, not merely inconvenient, continue with the current capable owner and say the capability did not change. If the necessary capability is unavailable, say so.
