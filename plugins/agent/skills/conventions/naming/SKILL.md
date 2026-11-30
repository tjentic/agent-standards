---
name: naming
description: Use when proposing a name for a file, command, flag, type, variable or module, or when reviewing one.
---

# Naming

Owns how plain a new name is, whatever it names.

## Agreed

- Name something plainly: add no prefix or qualifier that its folder, command or module already says, and pick
  the shortest name that is clear where it lives. A file in `~/.config/tjentic/` is not
  `trusted-trackers.toml` or `tj-config.toml`, and a module's items do not repeat the module's name. Why: the
  location already carries the word, so a repeated prefix makes every use read it twice. Source: Tommy,
  2026-11-29 ("again what is with the unnecessary prefices like trusted-trackers??", a repeat complaint).
- Before proposing a file, command, flag, type or variable name, read what its surrounding folder, command or
  module already says and drop the words that duplicate it. Source: Tommy, 2026-11-29.

```text
Location: ~/.config/tjentic/
Not:      trusted-trackers.toml, tj-config.toml
Instead:  config.toml, or azure.toml when it holds only Azure settings
```

## Check

For a new file, command, flag, type or variable name, check that it repeats nothing its location already says.
