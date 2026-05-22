Match [*Sub-Command*][Sub-Command]) with *Regular Expression*s

# Properties
| Value| Short |   Long  | Sub-Command | Inherited |
| :--: | :---: | :-----: | :---------: | :-------: |
| None |  `r`  | `regex` |     Add     |     ✅    |

# Details
- **Relation**
	- The [*Sub-Command*][Sub-Command] turns into a RegExp instead of a fixed string (and may require escapes)
	- Providing [*Sub-Command*][Sub-Command] is still necessary, unlike `builtin abbr` where you can directly pass the regExp to the flag.
	- This switch is essential for multiple [*Initial Arguments*][Initial_Arguments] permutations paired with the same [*Sub-Command*][Sub-Command] (`builtin abbr`'s restriction)
> [!TIP]
> Use `string escape --style=regex` for [*Sub-Command*][Sub-Command] for multiple permutations

- **Single Token**: The *Regular Expression* is only matched against the [*Sub-Command*][Sub-Command]) (not [*Initial Arguments*][Initial_Arguments]))
- **Use-case**: Matching *Sub-Command* dynamically
> [!TIP]
> Pair it with [*Function*](https://github.com/Drazape/fish-subAbbr/wiki/Switch:-Function "Use a command's output as the *Expansion*") to generate [*Expansions*](https://github.com/Drazape/fish-subAbbr/wiki/Positional:-Expansion "replacement string") based on the [*Sub-Command*][Sub-Command] on the command-line

- **Implementation**: It is directly passed to `builtin abbr` with the [*Sub-Command*][Sub-Command] as the value

# Usage
```fish
sub-abbr add … <REGEXP FLAG> (?:`--`) …
```

Sub-Command: https://github.com/Drazape/fish-subAbbr/wiki/Positional:-Sub-Command "Token to match & replace"
Initial_Arguments: https://github.com/Drazape/fish-subAbbr/wiki/Positional:-Initial-Arguments "Args preceding [*Sub-Command*][Sub-Command]"
