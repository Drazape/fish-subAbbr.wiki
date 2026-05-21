Show a reference manual — consisting of the [purpose](Home#Purpose "The purpose of the command") & [arguments](https://github.com/Drazape/fish-subAbbr#Arguments "All supported commands")

# Properties
| Value | Short |  Long  | Inherited |
| :---: | :---: | :----: | :-------: |
|  None |  `h`  | `help` |     ❌    |

# Details
- **Relation with other arguments**: All the other arguments are ignored with this switch
- **Implementation**: It uses [*fish-helpText*](https://github.com/Drazape/fish-helpText "Fish library to generate formatted ANSI reference texts") for transpiling the input into ANSI
- **Use**: Doesn't do any operation. Only for recalling command usage

# Usage
```fish
sub-abbr … <HELP FLAG> (?:`--`) …
```

> [!NOTE]
> Any other arguments (`…`) have no significance

##### [output](https://github.com/Drazape/fish-helpText/#fish-subabbr "Library's showcase")
