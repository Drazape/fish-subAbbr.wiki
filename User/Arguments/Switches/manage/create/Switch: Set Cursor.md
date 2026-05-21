Position the cursor at the delimiter present in the *Expansion*

# Properties
|        Value       | Short |      Long    | Inherited |
| :----------------: | :---: | :----------: | :-------: |
| Optional: Position |  `c`  | `set-cursor` |     ✅    |

# Details
- **Relation**
	- The cursor is put in a specific spot in the *Expansion* (a ` ` is still appended after the *Expansion* token)
	- The *Expansion* can't include the same characters as *Position* before *Position itself*; *Position* is deleted from the *Expansion*, with cursor taking its place
- **Use-case**: Putting arguments after the cursor; when there are arguments that need positioned before a specific argument
- **Implementation**: It is directly passed to `builtin abbr`, along with the value

# Usage
```fish
sub-abbr … <SET-CURSOR FLAG> (?:`--`) …
```
