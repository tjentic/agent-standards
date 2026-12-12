---
name: naming
description: Use when proposing a name for a file, command, flag, type, variable or module, or when reviewing one.
---

# Naming

Owns how plain a new name is, whatever it names.

- Pick the shortest name that is clear where it lives. Read what the surrounding folder, command or module already says and leave those words out: a file in `~/.config/mytool/` is `config.toml`, not `mytool-config.toml`, and a module's items omit the module's name.

```text
Location: ~/.config/mytool/
Not:      trusted-trackers.toml, mytool-config.toml
Instead:  config.toml
```

## Check

For a new file, command, flag, type or variable name, check that it repeats nothing its location already says.
