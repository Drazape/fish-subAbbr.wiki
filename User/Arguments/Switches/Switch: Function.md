Dynamically expand using a command's output as the *Expansion* string

# Properties
| Value| Short |    Long    | Inherited |
| :--: | :---: | :--------: | :-------: |
| None |  `f`  | `function` |     ✅    |

# Details
- **Relation**
	- The *Expansion* is determined by a command's output instead of a fixed string
- **Single token**: Just like `builtin abbr`, the *Function* must only comprise of a single command.
- **Use-case**: Dynamically generating expansions.
> [!TIP]
> Pair it with *Regex* to generate *Expansions* based on a dynamic *Sub-Command* on the command-line

- **Implementation**: Not passed to `builtin abbr`. The command is executed manually, but the same arguments are passed.

# Usage
```fish
sub-abbr … <REGEXP FLAG> (?:`--`) …
```

## Function
- **Scope**: Unlike Fish, the command can be anything and may even include custom arguments.
- **Argument**: The argument is called with the matched *Sub-Command* as the only argument (in)

> [!TIP]
> In case of a having the Function as a command with custom arguments, the *Sub-Command* will be the last argument
