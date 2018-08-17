## Flag Commands——标志指令
默认的标志位于flags.yml文件中，该文件允许启用标志并为新创建的领地设置标志的默认值。<br/>
标志的名称不能更改或本地化，只能启用/禁用标志。<br/>
此部分与/res lists指令不同。使用以下指令执行的操作会立即执行。<br/>
/ res check [ResidenceName] [FlagName] [PlayerName] - 检查住所在住所的标志或住宅的玩家旗帜。 如果你想知道是否允许“tp”，你可以使用/res check MyResidence tp，如果MyResidence领地已经设置了该标志，你会收到一个确认，例如“标志tp已被应用于领地MyResidence，Value= True <br/>
**/res clearflags [ResidenceName]** - 清除领地当前设置的所有标志。 <br/>
**/res flags** - 列出玩家或领地设置的所有标志。<br/>
**/res gset [GroupName] [FlagName] [true/false/remove] **- 为某权限组设置标志的值<br/>
/res lset [blacklist/ignorelist] [Material] - 从领地的blacklist或ignorelist中添加或删除一个方块。<br/>
/res lset info - 展示领地的blacklist或ignorelist设置。<br/>
/res pdel [ResidenceName] [PlayerName] - 删除一个玩家在某领地上的所有标志。如果当指令使用时该玩家正在领地中,则不会立即对玩家造成影响。<br/>
/res pset [PlayerName] [FlagName] [true/false/remove] - 设置某玩家的标志。<br/>
/res reset [ResidenceName] - 初始化某个领地的所有标志。当试图初始化一个领地的时候该指令十分有用。<br/>
/res set [ResidenceName] [FlagName] [true/false/remove] - 设置某领地的标志。当指令的发送者正站在一个领地内时，可以省略该指令的[ResidenceName]参数。当config.yml中的GUI选项开启时,直接使用/res set指令打开一个展示了该领地所有标志GUI的GUI界面,可以通过点击特点图标设置标志的值。<br/>
### Flag Names——标志名称
设置标志的值为 **true**, 允许该标志对应的动作。
设置标志的值为 **false**, 禁止该标志对应的动作。
设置标志的值为 **enable**, 启用该标志。
设置标志的值为 **disable**, 禁用该标志。
设置标志的值为 **remove**, 从一个领地中移除某标志。

**例子:** <br/>
允许所有玩家在一个领地内使用"build"标志,添加build标志。
**/res set** Z-Castle build true
允许特定玩家在一个领地内使用"build"标志,添加build标志。
**/res pset** Z-Castle johndoe build true
移除特定玩家在一个领地内的所有标志。
**/res pset** Z-Castle johndoe removeall
### 标志名称 - 介绍
