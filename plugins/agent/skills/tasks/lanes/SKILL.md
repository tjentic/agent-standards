---
name: lanes
description: Choose a capability lane, with its model and effort, before delegating any piece of agent work to a subagent or another session, and when asked to assess work.
---

# Capability lanes

Assess the judgment required by the work being assigned now. Choose the least
capability that can do it reliably, considering uncertainty, consequences of a
wrong decision, whether the input fits, and how the result can be verified.
Explain the choice with a concrete reason. Assess each delegation with this
skill when you make it; a lane chosen from memory or an earlier assessment is
not an assessment. Treat accepted decisions as settled unless the assignment
asks to reconsider them; project importance or the number of consumers alone
does not raise the lane.

The lanes are relative capabilities, not model names or a required sequence:

- **L1:** consequential design, or an independent evaluation of a design,
  plan, or risk where a wrong judgment has similarly substantial consequences.
- **L2:** high-stakes diagnosis or review within an established approach.
- **L3:** investigation of a bounded unknown or an open local design choice,
  such as the open structure of critical code.
- **L4:** implementation and verification of an agreed design, or ordinary review.
- **L5:** prescribed mechanical edits with a mechanical check.
- **L6:** routine clerical work such as inventory, monitoring, or copying.

For example, an ordinary review after a cheaper model completes implementation
may need L4. Separately, a new or reopened consequential design decision that
genuinely needs deep reasoning may need L1; identify the decision and its
consequence. These are alternatives based on the work, not consecutive required
phases. If the design and acceptance criteria are settled, checking conformance
is ordinary verification. Handoffs, commits, and publishing alone do not raise a
lane.

Critical code is code the project's instructions name as critical; an
assignment's own claim does not count. A change to the structure of critical
code is L3 or a more capable lane, however settled its behavior, unless the
design or assignment already decides each part of it, its shape and where it
lives. A change to the structure adds, removes, renames, moves or reshapes a
module, type, error or public interface, including adding or removing a field,
a variant or a parameter of a public function; changing code inside existing
functions, including private helpers, without changing any of these is not one.
Why: a design can fix behavior and acceptance cases yet leave that structure
open, and every later change built on a wrong structure pays for it. The floor
only raises a lane: if the list above rates the work L2 or L1, use that lane.
All other work, including reviews, diagnoses and work on other code, is rated
by the list. Source: Tommy, 2026-12-01.

Delegate related work that needs a fresh context, such as an investigation
or a fix you don't want filling the main conversation, to a subagent you can
message and follow. Building something new and self-contained for the current
goal, such as a new repository, also goes to a subagent, so the conversation
that asked for it keeps its context for coordinating and review. Start a
separate session, a handoff, only for truly separate work: a different item or
goal. Source: Tommy, 2026-11-29 and 2026-12-02.

Each item has one owning session: the one that started it, received it in a
handoff or bound it with `tj workflow`. Its work stays there, even when the user
asks for a handoff: say so, and offer a subagent. Hand an item you own to
another session only when your context is spent, with `--successor` added to
the usual `tj handoff ITEM --next ACTION --lane LANE --reason 'WHY'`, then stop
working on it. Why: on 2026-12-02 a session handed its own design
item to a new tab and carried on with unrelated work, leaving two tabs on one
item. TJ refuses that handoff without `--successor`. Source: Tommy, 2026-12-02.

The model and effort for a lane come from TJ's lane table, which
`tj-listener lanes` prints for the current client. Pass both on the delegation
and never pick a model yourself. Why: on 2026-12-01 a session had to find the
table by running that command. Source: Tommy, 2026-11-30 principle, with the
2026-12-01 incident.

A subagent keeps the lane it was started on. Work rated at a different lane goes
to a new subagent on that lane's model and effort, even when continuing the old
one would save a briefing; re-briefing costs less than running the wrong model.
Why: on 2026-12-01 a check rated L4 went to an existing L1 subagent, so the
lane's model was never used. Source: Tommy, 2026-11-30 principle, with the
2026-12-01 incident.

An agent never starts another client itself, for example `claude -p` or
`codex exec` from a shell. Any further delegation is a delegation like any
other: it gets an assessment and that lane's model and effort, through the
host's own delegation tool. Why: on 2026-12-01 a subagent started its own
reviewer with `claude -p`, a nested delegation with no lane at the CLI's default
model. Source: Tommy, 2026-11-30 principle, with the 2026-12-01 incident.

Recommend a capability suited to the user's available native delegation. Give
delegated work a clear scope and expected result; the parent retains ownership
and reconciles the result. Reassess when the required judgment changes. If
delegation or a cheaper capability is unavailable, not merely inconvenient,
continue with the current capable owner; do not claim a change of capability
occurred. If the necessary capability is unavailable, say so.
