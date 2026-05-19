# Properties
| Position | Required Arguments |
| :------: | :----------------: |
| `1`:`-3` |          1         |

> [!NOTE]
> ### Requirement
> This is the part that differentiates the built-in `abbr` from `sub-abbr`. If it is not to be passed, then `abbr` can be directly used.

# Details
- **Description**: These are the arguments that must precede on the command-line for the *Sub-Command* to be expanded.
- **Relation with other positionals**: The *Initial Arguments* given that precede the *Sub-Command* to be expanded become the *Initial Arguments* of the *Expansion* upon expansion
- **Variable Arguments**: Each argument is given seperately. This is to ensure that the expansion occurs for equifinal token expansions.
## Customizable Behavior
- [⚙️](#Switch:-Regard-Flags) **Ignored Flags**: Flags in the Initial Arguments on the command-line are ignored.
- [⚙️](#Switch:-Degrade) **`run0` Acknowledgement**: Expansion will be considered even if the command is prefixed with `run0` for elevation.
- [⚙️](#Switch:-Regular-Expressions) **Single Permutation**: Due to Fish's internal restrictions, you cannot have the same *Sub-Command* with different *Initial Argument* permutations (excluding the *Base Command* — the 1st argument) with plain text Sub-Command matching.

# Usage
```fish
sub-abbr <INITIAL_ARGUMENTS> <Sub-Command> <Expansion>
```

## Examples
> [!NOTE]
> The *Initial Arguments* are indicated in **Bold**

- `sub-abbr `**`jj`**` ci commit`
- `sub-abbr -0c `**`run0 nh os`**` switch 'switch % --bypass-root-check'`
