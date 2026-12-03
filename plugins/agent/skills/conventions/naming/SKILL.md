---
name: naming
description: Use when proposing a name for a file, command, flag, type, variable or module, or when reviewing one.
---

# Naming

Owns how plain a new name is, whatever it names.

- Pick the shortest name that is clear where it lives. Read what the surrounding folder, command or module already says and leave those words out: a file in `~/.config/tjentic/` is `config.toml`, not `tj-config.toml`, and a module's items omit the module's name.

```text
Location: ~/.config/tjentic/
Not:      trusted-trackers.toml, tj-config.toml
Instead:  config.toml, or azure.toml when it holds only Azure settings
```

## Check

For a new file, command, flag, type or variable name, check that it repeats nothing its location already says.
