## Flag Commands——标志指令
默认的标志位于flags.yml文件中，该文件允许启用标志并为新创建的领地设置标志的默认值。<br/>
标志的名称不能更改或本地化，只能启用/禁用标志。<br/>
此部分与/res lists指令不同。使用以下指令执行的操作会立即执行。<br/>
/ res check [ResidenceName] [FlagName] [PlayerName] - 检查住所在住所的标志或住宅的玩家旗帜。 如果你想知道是否允许“tp”，你可以使用/res check MyResidence tp，如果MyResidence领地已经设置了该标志，你会收到一个确认，例如“标志tp已被应用于领地MyResidence，Value= True <br/>
**/res clearflags [ResidenceName]**- 清除领地当前设置的所有标志。 <br/>
**/res flags** - 列出玩家或领地设置的所有标志。<br/>
**/res gset [GroupName] [FlagName] [true/false/remove] **- 为某权限组设置标志的值<br/>
/res lset [blacklist/ignorelist] [Material] - add/remove a material (block) from the residence's blacklist / ignorelist. Player needs to know what blocks are validated for this option.<br/>
/res lset info - list the Residence's blacklist/ignorelist settings.<br/>
/res pdel [ResidenceName] [PlayerName] - removes/deletes a player and its flags from the residence. It does not kick a player if they are still in the residence when the command is used.<br/>
/res pset [PlayerName] [FlagName_] [true/false/remove] - set flags on different players.<br/>
/res reset [ResidenceName] - resets all the flags on a residence to their defaults. Very useful when trying to get something to work and want to start from scratch.<br/>
/res set [ResidenceName] [FlagName] [true/false/remove] - set flags on residences. When standing in a residence, the residence name is not required. When the GUI option is enabled in the config.yml, using /res set with no arguments opens a GUI showing all the flags which can be set using the left/right mouse click.<br/>