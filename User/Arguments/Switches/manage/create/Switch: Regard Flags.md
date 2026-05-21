Acknowledge flags part of the *Initial Arguments*

# Properties
| Value | Short |      Long      | Inherited |
| :---: | :---: | :------------: | :-------: |
|  None |  `s`  | `regard-flags` |     ❌    |

# Details
- **Relation**: *Initial Arguments* (command-line): flags — if found as one of the *Initial Arguments* — aren't ignored, and must match for the expansion to occur
- **Use-case**: Abbreviations only meaningful with a specific flag
- **Effect**: It doesn't affect the passed *Initial Arguments*'s parsing, but makes abbreviations with flags passed (before `--`, obviously) expandable
- **Implementation**: It otherwise uses `builtin argparse` to filter the flags (ignoring positionals disguised as "flags" after `--`)

# Usage
```fish
sub-abbr … <REGARD-FLAGS FLAG> (?:`--`) …
```

## Examples
### `eza` Git status only in the long form with icons
Only show the Git status of files when in the long form, and icons are turned on
```fish
sub-abbr -s -- eza --long --icons{,\ --git}
```
