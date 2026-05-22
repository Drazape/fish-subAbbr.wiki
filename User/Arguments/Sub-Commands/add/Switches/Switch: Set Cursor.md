Position the cursor at the delimiter present in the [*Expansion*][Expansion]

# Properties
|        Value       | Short |      Long    | Sub-Command | Inherited |
| :----------------: | :---: | :----------: | :---------: | :-------: |
| Optional: Position |  `c`  | `set-cursor` |     Add     |     ✅    |

# Details
- **Relation**
	- The cursor is put in a specific spot in the [*Expansion*][Expansion] (a ` ` is still appended after the [*Expansion*][Expansion] token)
	- The [*Expansion*][Expansion] can't include the same characters as *Position* before *Position itself*; *Position* is deleted from the [*Expansion*][Expansion], with cursor taking its place
- **Use-case**: Putting arguments after the cursor; when there are arguments that need positioned before a specific argument
- **Implementation**: It is directly passed to `builtin abbr`, along with the value

# Usage
```fish
sub-abbr add … <SET-CURSOR FLAG> (?:`--`) …
```

Expansion: https://github.com/Drazape/fish-subAbbr/wiki/Positional:-Sub-Command "Token to match & replace"
