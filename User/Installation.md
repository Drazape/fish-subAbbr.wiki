# Dependencies
- [systemd](https://systemd.io/ "Escape strings for usage in systemd unit names") (`systemd-escape`)
- [fish-helpText][fish-helpText] (`help-text`)

# Procedure
The installation involves simply moving the directories
- [`functions`](https://github.com/Drazape/fish-subAbbr/tree/main/functions) (→ `$fish_function_path`)
- [`conf.d`](https://github.com/Drazape/fish-subAbbr/tree/main/conf.d)

to the appropriate paths in the host system, depending on the installation type

# Scope
## User
### Automatic: Package Manager
Auto-updates via the package manager  
[**Fisher**](https://github.com/jorgebucaran/fisher "Fish plugin manager"): `fisher install Drazape/fish-subAbbr`
### Manual
Move the directories into your Fish configuration in the home directory (`~/.config/fish/`):

## System
### Automatic
#### Script (local)
This locally installs the program and updates each time it is ran
```fish
curl -fsSL 'https://raw.githubusercontent.com/Drazape/fish-subAbbr/main/install.fish' | run0 fish -NP
```
#### Package Manager
As of now, there is no distribution package manager supported.

##### NixOS
A flake with convenient configuration options is planned.

###### Workaround
For now, the installation can be worked-around (with automatic updates). This way is not supported and may stop working after an update.

> [!WARNING]
> You will need to manually install the dependency: [fish-helpText][fish-helpText]

- `flake.nix`:
```nix
{
	inputs = {
		fish-subAbbr = {
				type="github"; owner="Drazape"; repo="fish-subAbbr";
				flake = false;
		};
		…
	};
	outputs = inputs@{ self, nixpkgs, …, ... }: {
		nixosConfigurations."yourHost" = nixpkgs.lib.nixosSystem {
			specialArgs = { inherit inputs; };
			…
		};
		…
	};
}
```
- Module with the Fish configuration:
```nix
{ inputs, … }: {
	…
	programs.fish = {
		shellInit = ( # Fish subcommand abbreviation (workaround)
			builtins.concatStringsSep "\n" (
				builtins.map builtins.readFile 
					(builtins.concatMap
						(componentType:
							let subDir = (inputs.fish-subAbbr + ("/"+componentType));
							in (builtins.map
								(baseName: (subDir + ("/"+baseName)))
								(builtins.filter
									(baseName: ((builtins.match ".*\.fish$" baseName) == []))
									(builtins.attrNames (builtins.readDir subDir)))))
						[ "functions" "completions" ]))
		) + ''
			…
		'';
		…
};
```

### Manual
The files must be moved to the vendor (`vendor_*.d`) system-wide path
- **Package Manager**: Normal system path managed by the package manager
- **Local**: Local directory for non-packaged programs

[fish-helpText]: https://github.com/Drazape/fish-helpText "Generate formatted console help reference texts"
