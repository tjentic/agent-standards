---
name: process-control
description: Use when finding, signalling or stopping a process from a shell, such as cleaning up a probe, a server or a leftover child.
---

# Process control

Owns how an agent finds and stops processes from its own shell.

## Agreed

- Never match a process by a pattern that also appears in your own command line, such as `pgrep -f`,
  `pkill -f` or `kill $(pgrep -f ...)`. The search matches the shell running the command and kills it. Stop a
  process by the PID you recorded when you started it (`$!`), or match its exact name with `pgrep -x`. Why: a
  cleanup command killed the agent's own running shell, which loses the session's work and output. Source:
  Tommy, 2026-11-29.

```text
Start:   server & server_pid=$!
Stop:    kill "$server_pid"
Not:     pkill -f "server --port 4000"   # also matches the shell that contains this text
```

## Check

For a command that finds or stops a process, check that its pattern cannot match your own command line.
