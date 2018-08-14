**前言:** 创建一个领地是非常简单的,并且你还可以通过修改一些选项进行更深层次的配置和保护。如果你浏览完以下内容后仍然无法理解，请前往SpigotMC帖内了解更多内容。
### 创建一个领地:
* 创建领地是非常简单的，你首先需要使用圈地工具(默认为木锄)选取两个点确定一块你想保护的区域。
* 或者你也可以通过使用指令 /res select [x] [y] [z] 选取区域。
* 如果你想将领地的高度扩大为天空至基岩(即无限高度), 输入 /res select vert 指令。
* 你也可以通过朝向你想扩张的方向并输入 /res select expand 指令进行扩张。
* 当你完成了所有设置时, 输入 /res create 指令创建你的领地。
### 说明: For the purpose of this explanation:
* \<residence> - 代表你想要编辑的领地的名称。
* \<player> - 代表你想要操作的玩家的名称。
* \<group> - 代表你想要操作的权限组的名称。
* \<flag> - 代表你想要使用的标志(flag)的名称。
* \<true/false/remove> - 可以设置为true或者false,改变一个flag的生效状态。False代表禁用, True代表启用。
  * True = 将会允许某个事件生效，比如如果fire标志为true,火焰就可以扩散。如果build标志为true,玩家就可以在领地上放置方块。
  * False = 将会禁止某个事件生效，比如如果pvp标志为false,玩家就不能互相攻击。
  * Remove = 将会将这个flag移除出领地或者玩家的设置。
### Flag Explanation: