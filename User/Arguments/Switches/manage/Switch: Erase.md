Erase a content-aware abbreviation by its identity

# Properties
|        Value       | Short |  Long  | Inherited |
| :----------------: | :---: | :----: | :-------: |
| Required: Identity |  `l`  | `list` |     ✅    |

# Details
- **Identity**: The identity can be obtained from the [List switch](https://github.com/Drazape/fish-subAbbr/wiki/Switch:-List "Get identities of loaded abbrs")
- **Uses**: Intuitively deletion in case of [RegExp](https://github.com/Drazape/fish-subAbbr/wiki/Switch:-Regular-Expression "Match *Sub-Command* with RegExp") context-aware abbreviations
- **Implementation**: The human ID is converted into the ID identified by `builtin abbr`
	- *RegExp*: the entire command-line
	- *Fixed String*: The Sub-Command (`builtin abbr` limitation)

> [!TIP]
> In case of Fixed Strings, it is always more intuitive to use the built-in `abbr --erase <Sub-Command>` (interactively)

# Usage
```fish
sub-abbr <ERASE FLAG>
```
