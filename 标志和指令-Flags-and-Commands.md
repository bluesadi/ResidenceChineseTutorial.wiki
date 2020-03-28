## Flag Commands——标志指令
默认的标志位于flags.yml文件中，该文件允许启用标志并为新创建的领地设置标志的默认值。<br/>
标志的名称不能更改或本地化，只能启用/禁用标志。<br/>
此部分与/res lists指令不同。使用以下指令执行的操作会立即执行。<br/>
/ res check [ResidenceName] [FlagName] [PlayerName] - 检查住所在住所的标志或住宅的玩家旗帜。 如果你想知道是否允许“tp”，你可以使用/res check MyResidence tp，如果MyResidence领地已经设置了该标志，你会收到一个确认，例如“标志tp已被应用于领地MyResidence，Value= True <br/>
**/res clearflags [ResidenceName]** - 清除领地当前设置的所有标志。 <br/>
**/res flags** - 列出玩家或领地设置的所有标志。<br/>
**/res gset [GroupName] [FlagName] [true/false/remove]** - 为某权限组设置标志的值<br/>
**/res lset [blacklist/ignorelist] [Material]** - 从领地的blacklist或ignorelist中添加或删除一个方块。<br/>
**/res lset info** - 展示领地的blacklist或ignorelist设置。<br/>
**/res pdel [ResidenceName] [PlayerName]** - 删除一个玩家在某领地上的所有标志。如果当指令使用时该玩家正在领地中,则不会立即对玩家造成影响。<br/>
**/res pset [PlayerName] [FlagName] [true/false/remove]** - 设置某玩家的标志。<br/>
**/res reset [ResidenceName]** - 初始化某个领地的所有标志。当试图初始化一个领地的时候该指令十分有用。<br/>
**/res set [ResidenceName] [FlagName] [true/false/remove]** - 设置某领地的标志。当指令的发送者正站在一个领地内时，可以省略该指令的[ResidenceName]参数。当config.yml中的GUI选项开启时,直接使用/res set指令打开一个展示了该领地所有标志GUI的GUI界面,可以通过点击特点图标设置标志的值。<br/>

### Predefined Flag List Permission Commands —— 预定义的标志列表权限命令
本项中的命令定义了创建领地时要使用的列表。 当执行**/res list apply**命令时，具有[PlayerName]或[GroupName]的领地名[ListName]将应用于领地。 **/res list** - 这种不带参数的命令使用时会显示一连串的帮助，列出了所有的可用指令供您选择，从中可以更改对领地，玩家或组的标志(flag)权限的预定义列表!<br/>
<br/>
**/res lists add [ListName]** - 创建一个标志权限列表<br/>
**/res lists remove [ListName]** - 移除一个标志权限列表<br/>
**/res lists apply [ListName] [ResidenceName]** - 将标志列表应用于现有的领地。这会覆盖与指定列表相同名称的标记设置。<br/>
**/res lists set [ListName] [FlagName] [true/false/remove]** - 启用/禁用或删除标志列表中的标志<br/>
**/res lists pset [ListName] [PlayerName] [FlagName] [true/false/remove]** - 启用/禁用或删除标志列表中的玩家标志。<br/>
**/res lists gset [ListName] [GroupName] [FlagName] [true/false/remove]** 启用/禁用或删除标志列表中的组标志。(“HOVER OVER事件”中显示/res list view错误！） <br/>
**/res lists view [ListName]** - 康康标记列表中的所有标记权限<br/>
<br/>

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
**admin** - 给予玩家设置领地的标志的权限。<br/>
**animalkilling** - 允许或禁止玩家杀死动物。<br/>
**animals** - 允许或禁止动物生成。<br/>
**anvil** - 允许或禁止使用铁砧。<br/>
**backup** - 允许或禁止玩家在领地内骑马。<br/>
**bank** - 允许或禁止玩家从领地银行存/取钱。<br/>
**beacon** - 允许或禁止玩家与信标交互。<br/>
**bed** - 允许或禁止玩家使用床(睡觉)。<br/>
**brew** - 允许或禁止玩家使用酿造台。<br/>
**bucket** - 允许或禁止玩家使用填满或空的桶。 已移除 - 已过期 <br/>
**bucketempty** - 允许或禁止玩家使用空的桶。 已移除 - 已过期 <br/>
**bucketfill** - 允许或禁止玩家使用填满的桶。 已移除 - 已过期 <br/>
**build** - 允许或禁止玩家在领地内建筑。<br/>
**burn** - 允许或禁止领地内的怪物燃烧。<br/>
**button** - 允许或禁止玩家使用按钮。<br/>
**cake** - 允许或禁止玩家食用蛋糕。<br/>
**canimals** - 允许或禁止自定义的动物生成。<br/>
**chat** - 允许或禁止玩家加入领地聊天房间。<br/>
**chorustp** - 允许或禁止玩家通过紫颂果传送到领地。<br/>
**cmonsters** - 允许或禁止自定义怪物生成。<br/>
**command** - 启用或禁止在领地内的命令方块。与commandblock标志一起使用。<br/>
**commandblock** - 允许或禁止与命令方块交互。<br/>
**container** - 允许或禁止箱子，发射器，熔炉等容器。<br/>
**coords** - 隐藏领地坐标。<br/>
**craft** - 允许使用 table, enchant and brew 标志。<br/>
**creeper** - 允许或禁止苦力怕爆炸。<br/>
**damage** - 允许或禁止领地内的实体造成伤害。<br/>
**day** - 设置领地内的时间。<br/>
**decay** - 允许或禁止领地内的树叶凋落。<br/>
**destroy** - 允许或禁止破坏方块，会覆盖build标志。<br/>
**diode** - 允许或禁止玩家使用红石中继器。<br/>
**door** - 允许或禁止玩家使用门和活板门。<br/>
**dragongrief** - 允许或禁止末影龙破坏方块。<br/>
**dryup** - 允许或禁止耕地干枯。<br/>
**dye** - 允许或禁止给绵羊染色。<br/>
**egg** - 允许或禁止与龙蛋交互。<br/>
**enchant** - 允许或禁止玩家使用附魔台。<br/>
**enderpearl** - 允许或禁止通过末影珍珠传送到领地。<br/>
**explode** - 允许或禁止领地内的爆炸。<br/>
**falldamage** - 允许或禁止领地内的掉落伤害。当关闭或禁止该选项时，玩家不会受到掉落伤害。<br/>
**fallinprotection** - 允许或禁止方块从领地上方掉落到领地内。(例如沙子和沙砾)。当设置为True或Removed的时候为允许。<br/>
**feed** - 允许或禁止喂食。<br/>
**fireball** - 允许或禁止火球。当设置为True或Removed的时候为允许。<br/>
**firespread** - 允许或禁止火焰蔓延。 当设置为True或Removed的时候为允许。<br/>
**flow** - 允许或禁止液体流动。当设置为True或Removed的时候为允许。<br/>
**flowinprotection** - 允许或禁止液体从领地外流向领地内。当设置为True或Removed的时候为允许。<br/>
**flowerpot** - 允许或禁止与花盆交互。<br/>
**glow** - 允许或禁止玩家进入领地时发光。<br/>
**grow** - 允许或禁止植物生长。<br/>
**healing** - 允许或禁止领地治疗领地居住者。<br/>
**hidden** - 从 /list 或 /listall 指令中隐藏该领地。<br/>
**hook** - 允许或禁止鱼竿钓到某实体。当设置为True或Removed的时候为允许。<br/>
**hotfloor** - 允许或禁止在岩浆方块上行走造成的伤害。<br/>
**iceform** - 允许或禁止结冰。<br/>
**icemelt** - 允许或禁止冰融化。<br/>
**ignite** - 允许或禁止点火。<br/>
**jump2** - 允许或禁止玩家跳上两个方块。<br/>
**jump3** - 允许或禁止玩家跳上三个方块。<br/>
**keepexp** - 允许或禁止玩家在死后保留等级。<br/>
**keepinv** - 允许或禁止玩家在死后保留背包。<br/>
**lavaflow** - 允许或禁止熔浆流动，覆盖flow标志。<br/>
**leash** - 允许或禁止拴绳。<br/>
**lever** - 允许或禁止玩家使用拉杆。<br/>
**mobexpdrop** - 允许或禁止怪物经验掉落。<br/>
**mobitemdrop** - 允许或禁止怪物物品掉落。<br/>
**mobkilling** - 允许或禁止杀死怪物。<br/>
**monsters** - 允许或禁止怪物生成。<br/>
**move** - 允许或禁止在领地内移动。<br/>
**nanimals** - 允许或禁止自然的动物生成。<br/>
**night** - 设置领地的时间为晚上。<br/>
**nmonsters** - 允许或禁止怪物生成。<br/>
**nodurability** - 允许或禁止物品耐久度损耗。<br/>
**nofly** - 允许或禁止在领地内飞行。覆盖residence.fly.override权限节点。<br/>
**nomobs** - 允许或禁止怪物进入领地。<br/>
**note** - 允许或禁止玩家使用音符盒。<br/>
**overridepvp** - 允许或禁止其他插件的PVP保护。<br/>
**piston** - 允许或禁止使用活塞。 True =允许活塞移动，false =禁止活塞移动。不控制放置或破坏活塞。<br/>
**pistonprotection** - 允许或禁止领地外的活塞移动至领地内 - 需要piston标志。当设置为False或Removed的时候为禁止。br/>
**place** - 允许或禁止方块的放置，覆盖build标志。<br/>
**pressure** - 允许或禁止玩家使用压力板。<br/>
**pvp** - 控制PVP。 True =允许PVP，false =玩家不能攻击其他玩家或驯服的狼。当设置为True或Removed的时候为允许。<br/>
**rain** - 设置领地内是否会下雨。<br/>
**redstone** - 提供lever, diode, button, pressure, note权限。<br/>
**respawn** - 允许或禁止自动复活一个玩家。<br/>
**riding** - 允许或禁止骑马。当设置为True或Removed的时候为允许。<br/>
**sanimals** - 允许或禁止动物的蛋生成动物。<br/>
**shear** - 允许或禁止剪羊毛。<br/>
**shop** - 将领地添加到特殊领地商店列表中。<br/>
**smonsters** - 允许或禁止怪物的蛋生成怪物。<br/>
**snowball** - 允许或禁止雪球攻击。<br/>
**snowtrail** - 允许或禁止雪傀儡移动造成的雪迹。<br/>
**spread** - 允许或禁止方块蔓延。<br/>
**subzone** - 允许或禁止创建子领地。<br/>
**sun** - 设置领地内的天气为天晴。<br/>
**table** - 允许或禁止玩家使用工作台。<br/>
**tnt** - 允许或禁止TNT爆炸。<br/>
**tp** - 允许或禁止传送到这个领地。<br/>
**trade** - 允许或禁止在领地内与村民进行交易。<br/>
**trample** - 允许或禁止在领地内践踏作物。<br/>
**trusted** - 将玩家添加至领地的信任列表并提供以下权限：use，tp，build，container，bucket，move，leash，animalkilling，mobkilling，shear。<br/>
**use** - 控制在领地中使用对物品的权限。 True =正常服务器规则，False =拒绝使用。包括门，箱子，熔炉，发射器，拉杆等。如果为True，覆盖container标志。
**vehicledestroy** - 允许或禁止载具毁坏。<br/>
**waterflow** - 允许或禁止水流，覆盖flow标志。<br/>
**witherdamage** - 允许或禁止领地内的凋零造成伤害。当设置为False或Removed的时候为禁止。<br/>
**witherdestruction** - 允许或禁止领地内凋零破坏方块。当设置为False或Removed的时候为禁止。当该标志设置为True时也需要explode设置为True<br/>
**wspeed1** - 设置领地内的移动速度为0.25.<br/>
**wspeed2** - 设置领地内的移动速度为1.0.