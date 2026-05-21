List the identity of each content-aware abbreviation loaded

# Properties
| Value | Short |  Long  | Inherited |
| :---: | :---: | :----: | :-------: |
|  None |  `l`  | `list` |     ✅    |

# Details
- **Relation with other arguments**: All the other arguments are ignored with this switch
- **Uses**
	- Intuitively erasing content-aware abbreviations (in case of [RegExp][RegExp])
	- Checking if a specific abbreviation already exists
- **Implementation**: The output from `abbr` is parsed to get the identity encoded into the function name, which is further parsed to generate a human-intuitive identity
- **Single ID**: Unlike `abbr` which can have the same identity repeated, a content-aware 

# Usage
```fish
sub-abbr <LIST FLAG>
```

## Output
- **Delimiter** (for each entry): New-line (`\n`)
- **Format**: *Initial Arguments* (?:`r`)`:`*Sub-Command*

> [!NOTE]
> *Sub-Command* in [Regular Expression][RegExp]s will be indicated with `r:`, while a fixed string *Sub-Command* will simply be `:`*Sub-Command*


[RegExp]: https://github.com/Drazape/fish-subAbbr/wiki/Switch:-Regular-Expression "Match *Sub-Command* with RegExp"
