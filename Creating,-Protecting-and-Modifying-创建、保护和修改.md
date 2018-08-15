**前言:** 创建一个领地是非常简单的,并且你还可以通过修改一些选项进行更深层次的配置和保护。如果你浏览完以下内容后仍然无法理解，请前往SpigotMC帖内了解更多内容。
### 创建一个领地:
* 创建领地是非常简单的，你首先需要使用圈地工具(默认为木锄)选取两个点确定一块你想保护的区域。
* 或者你也可以通过使用指令 /res select [x] [y] [z] 选取区域。
* 如果你想将领地的高度扩大为天空至基岩(即无限高度), 输入 /res select vert 指令。
* 你也可以通过朝向你想扩张的方向并输入 /res select expand 指令进行扩张。
* 当你完成了所有设置时, 输入 /res create 指令创建你的领地。
### 参数说明:
* \<residence> - 代表你想要编辑的领地的名称。
* \<player> - 代表你想要操作的玩家的名称。
* \<group> - 代表你想要操作的权限组的名称。
* \<flag> - 代表你想要操作的标志(flag)的名称。
* \<true/false/remove> - 可以设置为true或者false,改变一个flag的生效状态。False代表禁用, True代表启用。
  * True = 将会允许某个事件生效，比如如果fire标志为true,火焰就可以扩散。如果build标志为true,玩家就可以在领地上放置方块。
  * False = 将会禁止某个事件生效，比如如果pvp标志为false,玩家就不能互相攻击。
  * Remove = 将会将这个flag移除出领地或者玩家的设置。
### 标志说明:
* 以下是有关领地标志(flag)的一些介绍。
* 用棕色标记的条目仅适用于领地，不适用于玩家。
* 除非另有说明，所有的flag的默认值为true。
* \<admin> - 允许或禁止玩家在为领地设置flag。 True =允许，false =不允许。默认为false。该flag仅适用于玩家。
* \<animals> - 允许或禁止动物生成。 True =允许生成，false =禁止生成。也包括外部命令，例如/spawnmob。动物包括：鸡，牛，猪，羊，狼，兔，马。

* \<animalkilling> - 允许或禁止玩家杀死动物。

* \<brew> - 允许或禁止玩家使用酿造台。

* \<bed> - 允许或禁止玩家使用床。
* \<button> - 允许或禁止玩家使用按钮。

* \<burn> - 允许或禁止领地中的怪物燃烧。

* \<build> - 控制建筑权限(放置和破坏方块)，也可以防止践踏农作物。True =允许建筑，false =禁止建筑。

* \<cake> - 允许或禁止玩家吃蛋糕。

* \<craft> - Gives table, enchant, brew flags.

* \<container> - 控制使用任何与GUI界面有关的物品的能力，包括：箱子，发射器，熔炉，还有唱片机。 True =允许使用，false =禁止使用。
* \<creeper> - 控制苦力怕爆炸。True=苦力怕爆炸并且会破坏地形，False=苦力怕不会对玩家或方块造成伤害。不会阻止苦力怕生成。


* \<damage> - 控制领地中对玩家造成的任何伤害。True =正常伤害，false =防止伤害。

* \<destroy> - 允许或禁止破坏方块，会覆盖build标志。

* \<diode> - 允许或禁止玩家使用红石中继器。

* \<door> - 允许或禁止玩家使用门和活板门。
* \<enchant> - 允许或禁止玩家附魔。

* \<firespread> - 允许或禁止火焰蔓延。True=允许火焰蔓延，False=禁止火焰蔓延。

* \<flow> - 允许或禁止液体流动。 True =允许，false =禁止。

* \<healing> - 控制区域是否自动治愈玩家。 True =每秒回复半点血量，False=正常服务器规则。

* \<hiden> - 从 /list 或 /listall 指令中隐藏该领地。

* \<ignite> - 允许或禁止点火。True=允许点火，False=防止点火。

* \<lavaflow> - 允许或禁止熔浆流动，覆盖flow标志。

* \<leash> - 允许或禁止拴绳。

* \<lever> - Allows or denys players to use levers.

* \<monsters> - Controls monsters spawning. True = allows spawning, false = prevents spawning. Includes external commands such as /spawnmob. Monsters include: Creeper, Giant, Monster (Human mob/Steve), Skeleton, Spider, (Pig)Zombie.

* \<mobkilling> - Allows or denys mob killing.

* \<move> - Controls whether player/group can move inside the residence. True = normal movement, false = denies entry.

* \<note> - Allows or denys players to use note blocks.

* \<nofly> - Allows or denys fly in residence. Overrides with residence.fly.override permission node.

* \<place> - Allows or denys only placement of blocks, overrides the build flag.

* \<piston> - Controls use of pistons. True = pistons operate normally, false = pistons do not change state. Does not control placing or breaking pistons.

* \<pvp> - Controls PVP. True = designates PVP arena, false = players cannot attack other players or tamed wolves in the residence.

* \<pressure> - Allows or denys players to use pressure plates.

* \<redstone> - Gives lever, diode, button, pressure, note flags.

* \<subzone> - Controls ability to make subzones. True = allowed, false = disallowed. Defaults to false. If set on a residence, allows or disallows subzones of the residence.

* \<shear> - Allows or denys sheep shear.

* \<table> - Allows or denys players to use workbenches.

* \<tnt> - Controls TNT explosions. True = TNT explodes and damages as normal, false = TNT does no damage to players or blocks. Does not prevent TNT placing or breaking.

* \<trusted> - Adds player as friend to residence and adds flags: use, tp, build, container, bucket, move, leash, animalkilling, mobkilling, shear.

* \<tp> - Controls teleportation in the residence. True = allows teleports, false = prevents teleports.

* \<use> - Controls ability to use/access objects in the residence. True = normal server rules, false = denies usage. This includes doors, chests, furnaces, dispensers, levers etc. Overrides 'container' if applicable.

* \<vehicledestroy> - Allows or denys vehicle destroy.

* \<waterflow> - allows or denys water flow, overrides flow.

* \<command> - allows or denys command use in residence.

* \<nomobs> - prevents monsters from entering residence.