## Flag Commands
Flags defaults are located in the flags.yml file which enables the usage of flags and set defaults for newly created residences. The flag names cannot be changed or localized (different languages), only enable/disable the use of the flag. This section is not the same as /res lists commands. Actions taken using commands below are executed immediately. /res check [ResidenceName] [FlagName] [PlayerName] - checks the residence for a flag on the residence or a player flag in the residence. If you wanted to know if "tp" was allowed, you could use /res check MyResidence tp and if it were set, you would get a confirmation like "Flag tp applies to player zrips for residence MyResidence, value = True
/res clearflags [ResidenceName] - removes all currently set flags in a residence.
/res flags - this provides the player with a list of flags which can be set on a residence or player.
/res gset [GroupName] [FlagName] [true/false/remove] - set flags on different groups.
/res lset [blacklist/ignorelist] [Material] - add/remove a material (block) from the residence's blacklist / ignorelist. Player needs to know what blocks are validated for this option.
/res lset info - list the Residence's blacklist/ignorelist settings.
/res pdel [ResidenceName] [PlayerName] - removes/deletes a player and its flags from the residence. It does not kick a player if they are still in the residence when the command is used.
/res pset [PlayerName] [FlagName_] [true/false/remove] - set flags on different players.
/res reset [ResidenceName] - resets all the flags on a residence to their defaults. Very useful when trying to get something to work and want to start from scratch.
/res set [ResidenceName] [FlagName] [true/false/remove] - set flags on residences. When standing in a residence, the residence name is not required. When the GUI option is enabled in the config.yml, using /res set with no arguments opens a GUI showing all the flags which can be set using the left/right mouse click.