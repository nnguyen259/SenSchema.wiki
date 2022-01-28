# Flags

Flags are used in multiple places, such as the magic, item, and monster tables.
They are encoded as null-terminated ASCII strings.
Order doesn't seem to matter, but they are normally sorted.

| Flag | Description |
|------|-------------|
| 0 | Probably a placeholder for otherwise empty flag sets/strings. |
| A | ? |
| B | For magic/items this means they can be used in battle. For monsters, unknown effect. |
| C | Can be used out of battle. |
| D | Do not move, i.e. only allow targets that are in range. |
| E | Can target enemies. |
| F | (not used) |
| G | (only bosses) ? |
| H | ? |
| I | Guarantee hit, ignoring AGL/evasion (but not shields or magic evasion). |
| J | ? |
| K | (only non-human bosses) ? |
| L | ? |
| M | ? |
| N | (normal attack only) ? |
| O | (Shadow Stitch only) ? |
| P | Can target party members. |
| Q | ? |
| R | Can target KO targets. |
| S | ? |
| T | ? |
| U | ? |
| V | ? |
| W | ? |
| X | ? |
| Y | ? |
| Z | Effect descriptions (first line of craft/item/etc description) is only auto-generated when this flag is _not_ present. |