## Flag Commands——标志指令
默认的标志位于flags.yml文件中，该文件允许启用标志并为新创建的领地设置标志的默认值。<br/>
标志的名称不能更改或本地化，只能启用/禁用标志。<br/>
此部分与/res lists指令不同。使用以下指令执行的操作会立即执行。<br/>
/ res check [ResidenceName] [FlagName] [PlayerName] - 检查住所在住所的标志或住宅的玩家旗帜。 如果你想知道是否允许“tp”，你可以使用/res check MyResidence tp，如果MyResidence领地已经设置了该标志，你会收到一个确认，例如“标志tp已被应用于领地MyResidence，Value= True <br/>
**/res clearflags [ResidenceName]** - 清除领地当前设置的所有标志。 <br/>
**/res flags** - 列出玩家或领地设置的所有标志。<br/>
**/res gset [GroupName] [FlagName] [true/false/remove]** - 为某权限组设置标志的值<br/>
/res lset [blacklist/ignorelist] [Material] - 从领地的blacklist或ignorelist中添加或删除一个方块。<br/>
/res lset info - 展示领地的blacklist或ignorelist设置。<br/>
/res pdel [ResidenceName] [PlayerName] - 删除一个玩家在某领地上的所有标志。如果当指令使用时该玩家正在领地中,则不会立即对玩家造成影响。<br/>
/res pset [PlayerName] [FlagName] [true/false/remove] - 设置某玩家的标志。<br/>
/res reset [ResidenceName] - 初始化某个领地的所有标志。当试图初始化一个领地的时候该指令十分有用。<br/>
/res set [ResidenceName] [FlagName] [true/false/remove] - 设置某领地的标志。当指令的发送者正站在一个领地内时，可以省略该指令的[ResidenceName]参数。当config.yml中的GUI选项开启时,直接使用/res set指令打开一个展示了该领地所有标志GUI的GUI界面,可以通过点击特点图标设置标志的值。<br/>
### Flag Names——标志名称
设置标志的值为 **true**, 允许该标志对应的动作。<br/>
设置标志的值为 **false**, 禁止该标志对应的动作。<br/>
设置标志的值为 **enable**, 启用该标志。<br/>
设置标志的值为 **disable**, 禁用该标志。<br/>
设置标志的值为 **remove**, 从一个领地中移除某标志。<br/>

**例子:** <br/>
允许所有玩家在一个领地内使用"build"标志,添加build标志。<br/>
**/res set** Z-Castle build true<br/>
允许特定玩家在一个领地内使用"build"标志,添加build标志。<br/>
**/res pset** Z-Castle johndoe build true<br/>
移除特定玩家在一个领地内的所有标志。<br/>
**/res pset** Z-Castle johndoe removeall<br/>
### 标志名称 - 介绍
**admin** - gives a player permission to change flags on a residence.<br/>
**animalkilling** - allow or deny animal killing.<br/>
**animals** - allow or deny animal spawns.<br/>
**anvil** - allow or deny use of an anvil.<br/>
**backup** - allow or deny riding a horse in a residence.<br/>
**bank** - allow or deny deposit/withdraw money from a residence bank.<br/>
**beacon** - allow or deny interaction with beacon.<br/>
**bed** - allow or deny players use of a bed (sleep).
**brew** - allow or deny players using a brewing stand.<br/>
**bucket** - allow or deny bucket filling or emptying.<br/> REMOVED - DEPRECATED
**bucketempty** - allow or deny empty buckets.<br/> REMOVED - DEPRECATED
**bucketfill** - allow or deny filling a bucket with any liquid.<br/> REMOVED - DEPRECATED
**build** - allow or deny building anything in a residence.<br/>
**burn** - allow or deny Mob combustion in a residence.<br/>
**button** - allow or deny players using a button.<br/>
**cake** - allow or deny players eating cake.<br/>
**canimals** - allow or deny custom animal spawns.<br/>
**chat** - allow or deny joining chat room in a residence.<br/>
**chorustp** - allow or deny teleporting to a residence with chorus fruit.<br/>
**cmonsters** - allow or deny custom monster spawns.<br/>
**command** - ENABLE or DISABLE comamnd block use in residences.<br/> Use with commandblock flag.<br/>
**commandblock** - allow or deny command block interaction.<br/>
**container** - allow or deny use of furnaces, chests, dispensers, etc...
**coords** - hides residence coordinates.<br/>
**craft** - grants table, enchant and brew flags.<br/>
**creeper** - allow or deny creeper explosions.<br/>
**damage** - allow or deny all entity damage in a residence.<br/>
**day** - sets day time in residence.<br/>
**decay** - allow or deny decaying in a residence.<br/>
**destroy** - allow or deny destruction of blocks, overrides the build flag.<br/>
**diode** - allow or deny players use of redstone repeaters.<br/>
**door** - allow or deny players opening/closing of doors and trap doors.<br/>
**dragongrief** - allow or deny ender dragon block griefing.<br/>
**dryup** - allow or deny land from drying up.<br/>
**dye** - allow or deny sheep dyeing.<br/>
**egg** - allow or deny interaction with dragon egg.<br/>
**enchant** - allow or deny players using enchantment tables.<br/>
**enderpearl** - allow or deny teleporting to a residence with enderpearl in hand.<br/>
**explode** - allow or deny explosions in a residence.<br/>
**falldamage** - allow or deny fall damage in a residence.<br/> When negated/denied, player will not suffer fall damage.<br/>
**fallinprotection** - allow or deny falling blocks into a residence from above it.<br/> (e.<br/>g.<br/> sand, gravel & from sand cannons). Default is allow when set to true or removed.<br/>
**feed** - allow or deny feeding occupants.<br/>
**fireball** - Allow or deny fire balls. Default is allow when set to true or removed.<br/>
**firespread** - allow or deny fire spread. Default is allow when set to true or removed.<br/>
**flow** - allow or deny liquid flow.<br/> Default is allow when set to true or removed.<br/>
**flowinprotection** - allow or deny water flow into residence from outside.<br/> Default is allow when set to true or removed.<br/>
**flowerpot** - Allow or deny interaction with flower pot.<br/>
**glow** - allow or deny players glowing when entering a residence.<br/>
**grow** - allow or deny plant growing.<br/>
**healing** - allow or deny healing its occupants.<br/>
**hidden** - allow or deny residence from list or listall commands.<br/>
**hook** - allow or deny fishing rod hooking of entities.<br/> Default is allow when set to true or removed.<br/>
**hotfloor** - allow or deny damage from walking on magma blocks.<br/>
**iceform** - allow or deny ice forming.<br/>
**icemelt** - allow or deny ice melting.<br/>
**ignite** - allow or deny fire ignition.<br/>
**jump2** - allow or deny player jumping up 2 blocks.<br/>
**jump3** - allow or deny player jumping up 3 blocks.<br/>
**keepexp** - allow or deny players keeping experience after death.<br/>
**keepinv** - allow or deny players keeping inventory after death.<br/>
**lavaflow** - allow or deny lava flow, overrides flow.<br/>
**leash** - allow or deny animal leashing.<br/>
**lever** - allow or deny players use of levers.<br/>
**mobexpdrop** - allow or deny mob dropping experience on death.<br/>
**mobitemdrop** - allow or deny mob dropping items on death.<br/>
**mobkilling** - allow or deny mob killing.<br/>
**monsters** - allow or deny monster spawns.<br/>
**move** - allow or deny movement in the residence.<br/>
**nanimals** - allow or deny natural animal spawns.<br/>
**night** - sets night time in residence.<br/>
**nmonsters** - allow or deny natural monster spawns.<br/>
**nodurability** - allow or deny item durability loss.<br/>
**nofly** - allow or deny fly in residence.Fly permission must be enabled on server for this to take effect.<br/>
**nomobs** - allow or deny monsters from entering a residence.<br/>
**note** - allow or deny players use of note blocks.<br/>
**overridepvp** - allow or deny override any plugin with pvp protection.<br/>
**piston** - allow or deny pistons from pushing or pulling blocks in the residence.<br/>
**pistonprotection** - ENABLE or DISABLE piston block move in or out of residence - also requires piston flag.<br/> Default is set to disabled when set to false or removed.<br/>
**place** - allow or deny placement of blocks, overrides the build flag.<br/>
**pressure** - allow or deny players use of pressure plates.<br/>
**pvp** - allow or deny pvp in the residence.<br/> Default is allow when set to true or removed.<br/>
**rain** - Sets weather to rainy in residence.<br/>
**redstone** - Gives lever, diode, button, pressure, note flags.<br/>
**respawn** - allow or deny automatically respawning a player.<br/>
**riding** - allow or deny riding a horse.<br/> Default is allow when set to true or removed.<br/>
**sanimals** - allow or deny spawner or spawn egg animal spawns.<br/>
**shear** - allow or deny sheep shearing.<br/>
**shop** - adds residence to special residence shop list.<br/>
**smonsters** - allow or deny spawner or spawn egg monster spawns.<br/>
**snowball** - allow or deny snowball knockback.<br/>
**snowtrail** - allow or deny snowman snow trails.<br/>
**spread** - allow or deny block spreading.<br/>
**subzone** - allow or deny a player to make subzones in the residence.<br/>
**sun** - Sets weather to sunny in residence.<br/>
**table** - allow or deny players to use workbenches.<br/>
**tnt** - allow or deny tnt explosions.<br/>
**tp** - allow or deny teleporting to the residence.<br/>
**trade** - Allow or deny villager trading in residence.<br/>
**trample** - Allow or deny crop trampling in residence.<br/>
**trusted** - gives build, use, move, container and tp flags.<br/>
**use** - allow or deny use of doors, lever, buttons, etc...
**vehicledestroy** - allow or deny vehicle destroy.<br/>
**waterflow** - allow or deny water flow, overrides flow.<br/>
**witherdamage** - allow damage from a wither inside a residence. Default is deny when set to false or removed.<br/>
**witherdestruction** - allow damage to blocks from a wither inside a residence. Default is deny when set to false or removed.<br/> **Requires explode flag set to true when withdestruction is set to true.<br/>
**wspeed1** - Change players walk speed in residence to 0.25.<br/>
**wspeed2** - Change players walk speed in residence to 1.0.