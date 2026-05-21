Match *Sub-Command* with *Regular Expression*s

# Properties
| Value| Short |   Long  | Inherited |
| :--: | :---: | :-----: | :-------: |
| None |  `r`  | `regex` |     ✅    |

# Details
- **Relation**
	- The *Sub-Command* turns into a RegExp instead of a fixed string (and may require escapes)
	- Providing *Sub-Command* is still necessary, unlike `builtin abbr` where you can directly pass the regExp to the flag.
	- This switch is essential for multiple *Initial Arguments* permutations paired with the same *Sub-Command* (`builtin abbr`'s restriction)
> [!TIP]
> Use `string escape --style=regex` for *Sub-Command* for multiple permutations

- **Single Token**: The *Regular Expression* is only matched against the *Sub-Command* (not *Initial Arguments*)
- **Use-case**: Matching *Sub-Command* dynamically
> [!TIP]
> Pair it with *Function* to generate *Expansions* based on the *Sub-Command* on the command-line

- **Implementation**: It is directly passed to `builtin abbr` with the *Sub-Command* as the value.

# Usage
```fish
sub-abbr … <REGEXP FLAG> (?:`--`) …
```
