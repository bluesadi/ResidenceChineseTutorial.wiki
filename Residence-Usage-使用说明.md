# **指令列表**  
完整命令列表和有关命令用法的说明如下所述。 [ ] 括号表示要提供的附加参数. 不要包括括号本身（例如我想创建一个领地要输入/res create [领地名],我需要输入的是/res create 2333 而不是/res create [2333])  如果想要以管理身份使用指令, 输入 **/resadmin** 而不是 **/res**

## **基本指令**  
**/res ?** [_页数_] - 显示帮助. 输入页数来换页. 默认从第一页开始.  
**/resadmin** - 当你想用管理员权限来使用领地插件，你随时都可以使用这个指令来替换/res。

## **选择指令**  
**/res select** [_x y z_] - 选择要保护的长方体区域，使用选择工具（默认为木斧）或指定由你站着的位置的X，Y和Z点作为距中心点的区域选择。栗子: **/res select 10 5 10** 将会选择一个 宽21  x 高11  x 长21 的领地，也就说是说两倍你的选择的xyz点，再加上你现在站着的那一格，所以就是10x2+1 5x2+1 10x2+1,也就是 21x11x21的大小。
**/res select chunk** - 选择整个区块进行保护。
**/res select auto** - 启动自动选择过程。  
**/res select expand** [_amount_] - 按照您的朝向来选择 
**/res select size** - 显示已选择区域的价值
**/res select shift** [_amount_] - 向您的朝向移动您的区域  
**/res select vert** - 将选择范围从天空扩展到基岩。
**/res select sky** - 将选择范围扩展到天空。 
**/res select bedrock** - 扩展基岩的选择。  
**/res select worldedit** - 使用WorldEdit来选择区域  
**/res select coords** - 显示选定的坐标。   
**/res select residence** - 选择您目前所在的领地

## **创建指令**  
**/res create** [_领地名_] - 创建一个领地。使用选择工具或/res选择[x y z]指令来选择起始[x y z]点和结束[x y z]点后使用。 
**/res area** [_add_/_remove_/_replace_] [_areaID_] - 添加或删除领地区域。这些可以与同一个领地区域重叠。 
**/res auto** [_ResidenceName_] [_radius_] -  使用groups.yml文件中的最大允许设置创建领地，MaxEastWest，MaxNorthSouth，MaxUpDown和MaxHeight所设置的值来作为住宅的大小。
**/res remove** [_ResidenceName_] - 按名称来删除领地.  
**/res removeall** -删除你所有的领地.  
**/res setmain** [_ResidenceName_] - 将领地设置为聊天的前缀，表明您的主要领地。注意。应在** Optimizations - > GlobalChat - > Enabled **部分的配置文件中来启用此功能。
**/res subzone** [_SubZoneName_] - 为您的领地创建一个子领地，您必须是领地的所有者才可以执行此操作。

## **信息指令**  
**/res area list** [_residence_] - 列出领地区域
**/res area listall** [_residence_] - 列出领地区域以及其坐标
**/res current** - 显示你目前所在的领地 (从插件版本 2.3.3 开始).  
**/res info**  - 获取领地信息，留下来查看您所领地的信息。当您居住在包含子领地的领地时，“子领地：##（##）”将出现在底部。这表示领地中有多少个子领地，（##）提供多级子领地计数。
**/res list** - 列出您所拥有的领地  
**/res listall** - 列出所有领地
**/res limits** - 列出所有重要限制  
**/res sublist** [_residence_] - 列出当前领地的子领地及其所有者。在领地内时，不需要提供领地名。要向前或向后翻页，请使用底部的上一页和下一页。通过单击结果中的名称，可以单击子领地直接传送玩家。
**/res tool** -  这为玩家提供了在标记起始和结束位置时选择工具用于领地插件。将返回两行：
**- 选择工具:** WOOD_HOE (或一些其他的工具)  
**- 休息工具:** STRING  这不会给玩家增加任何值, 如果有什么可以改变方块ID: #0290. The # associated with the tool itself.  与工具本身有关
**/res version** - 列出插件版本信息。  

## **实用指令**  
**/res command** [_ResidenceName_] [_allow/block/list_] - 允许或阻止使用领地中使用的命令的另一个安全级别。 使用 **/res command list** 指令将显示领地允许或阻止的所有命令。貌似需要使用 **/res command list** 指令以获取列表。这不遵循上面的参数或使玩家能够检查另一个领地的命令而不实际存在。还没有需要的删除选项，验证不应该允许和阻止相同的命令（但他目前有）。有一个选项来查看正在验证的命令将会是一个奖励。  
**/res compass** [_ResidenceName_] - 将指南针设置为指向领地。如果你拿着指南针，它会引导你回到你的领地？或者这是完全不同的做法？我也不确定？  
**/res current** - 告诉你你所居住的领地。  跟 **/res info** 差不多, 但是这只显示 "你目前所在的领地的领地名".  
**/res confirm** - 用于某些操作需要确认/批准才能继续的情况。与删除计算机中的文件非常相似（你要删除你计算机内的1TB种子吗？(Y/N))，它会提示您确定要删除它，因为操作无法撤消。
**/res expand** [_amount_] - 使用现有的领地向您所面向的方向按照指定金额扩展领地。同样适用于多个页面的 **/res select expand** [_amount_] , 点击上一页或者下一页来换页.  
**/res contract** [_amount_] - 按照指定金额合同现有领地。同样适用于 **/res select contract** [_amount_]  For multiple pages, click on Prev Page or Next Page. To teleport to a subzone, hover over name and click.  
**/res default** [_residence_] - Restores residence to default flags.  
**/res gui** - this is similar to pressing escape on some keyboards to close the chat window showing the commands you may have entered previously.  Not all operating systems recognize pressing an Esc button on a keyboard.  This command helps in this scenario.  
**/res give** [_residence_] [_player_] - Gives residence to another player. Player must be online and you have to own the residence.  
**/res material** [_Material_] - this doesn't appear to do anything but return "Invalid Material...".  If there is a specific type of material this works for, we need to provide a list to show it, or explain better what this is used for and why.  
**/res message** [_residence_] [_enter_/_leave_] [_message_] - sets a enter or leave area message. You can omit the [_residence_] argument if you are standing in it.  
**/res message** [_residence_] **remove** [_enter_/_leave_] - removes a enter or leave message.  
**/res mirror** [_source_] [_target_] - mirrors permissions from one residence to another. You must be owner of both to do this.  
**/res rename** [_OldName_] [_NewName_] - Rename a residence. For subzones, OldName must the full name (parent.subzone), while NewName is only the new name.  
**/res renamearea** [_residence_] [_OldName_] [_NewName_] - Rename a physical area attached to a residence.  
**/res show [_ResidenceName_] - will show a visual effect outlining the residence provided.  If standing in the residence, the _ResidenceName_ is not required.  
**/res signconvert** - this will attempt to convert the saved sign data from 3rd party plugins.  I'm not sure what the usage is here or an example of when/why someone needs to use this command.  
**/res tp** [_residence_] - teleport to a residence location. Use **/res tpset** first to set the tp location for players to go to.  
**/res tpconfirm** - teleports the player to a residence when teleportation is not safe to do so.   
**/res tpset** - set the exact teleport location in your residence including where you are facing.  
**/res unstuck** - moves you outside the protected area your in when you are unable to move.  
  
  
## **Chat Commands**  
Chat channels are private chat sessions that only those who join "that channel" can see/reply to messages in them.  All users not in the chat channel will not be part of the conversations.  
**/res rc** [_ResidenceName_] - Joins current or defined residence chat channel.  
**/res rc leave** - Leaves the current residence chat channel.  
**/res rc setcolor** [_ColorCode_] - Sets residence chat channel text color.  
**/res rc setprefix** [_NewName_] - Sets residence chat channel prefix.  
**/res rc kick** [_PlayerName_] - Kicks a player from the channel.    

## **Market / Economy Commands**  
**/res lease** [_renew_/_cost_] [_residence_] - renew / show cost of renewing a residence. Cost only applies if using iConomy.  
**/res market list** - view the list of residences for sale.  
**/res market info** [_residence_] - view info on a residence for sale.  
**/res market sell** [_residence_] [_amount_] - put up a residence for sale.  
**/res market unsell** [_residence_] - stop selling a residence.  
**/res market buy** [_residence_] - buy a residence previously added to the sell list.  
**/res market rentable** [_residence_] [_cost_] [_days_] **repeat:** [_t_/_f_] - Make a residence rentable for [days] number of days at a time, at [_cost_] for that time period. If **repeat:t**, the residence will be rentable again automatically at the expire of the current renter.  
**/res market rent** [_residence_] **repeat:**[_t_/_f_] - rent a residence, if repeat is true the residence will be re-rented upon expire automatically as long as the owner has **repeat:t** for the rentable.  
**/res market release** [_residence_] - remove a residence from rent or rentable status.  
  
  
## **Shop Commands**
**/res shop** - displays the list of Shop commands used to create, like and vote on shops.  This provides a listing of "approved" shopping areas within the world making them more visible than just a sign.  
**/res shop list** - view a list of approved shops in the world.  
**/res shop createboard** [_Place_]w- creates a Shop Board where all shops can be listed.  
**/res shop vote** [_ResidenceName_] [_Amount_] - allows players to vote 1-10 on the popularity or approval rating of the shop.  
**/res shop like** [_ResidenceName_] - allows players to "like" a shop.  Similar to liking a post on a social site.  
**/res shop votes** [_ResidenceName_] [_PageNumber_] - displays all the votes for a residence with paging available if more than one page exists.  
**/res shop likes** [_ResidenceName_] [_PageNumber_] - displays all the likes for a residence with paging available if more than one page exists.  
**/res shop setdesc** [_Text_] - sets a text message/description for a Shop.  Color code is supported and multi-lines (use /n for a new line).  
  
  
## **Residence Bank Commands**
**/res bank** [_deposit/withdrawal_] [_ResidenceName_] [_Amount_] - deposits or withdraws money of a Residence Bank.  The residence must have the **bank** flag set to true.  
**/res resbank** [_deposit/withdrawal_] [_Amount_]  - deposits or withdraws money of a Residence Bank.  The residence must have the **bank** flag set to true and you must be standing in the residence.  
  
  
## **Admin Commands**  
**/resadmin lease set** [_residence_] [_#days_/_infinite_] - sets a lease on a residence to expire in # days or to never expire.  
**/resadmin removeall** [_player_] - remove all residences owned by a player.  
**/resadmin setowner** [_residence_] [_player_] - change a residences owner to another player.  
**/resadmin server** [_residence_] - set a Residence to server owned.  
**/resadmin signupdate** - this command updates signs (sign update), not (signup date). This effects only market signs.  
**/resload** - Loads the residence plugin. NOTE Any changes in res.yml will not be overwritten. Use this setting if you recently added/changed res.yml and want to push the changes to the server.  
**/resreload** - Reloads the residence plugin. NOTE Will overwrite any changes in the res.yml to the settings originally loaded with the plugin/server. Do not use if you added/changed anything in res.yml. Use **/resload** instead.  
**/resworld remove** [_world_] - Removes every residence in a world. NOTE: Be very careful with this as it will remove all residences saved in the specified world and CANNOT be undone.  

## **Console Commands**
**res listall -a** - Provides a complete listing of all residences without pagination. Note: If your world has thousands of residences, it could cause slight lag until the list completes.  
**res listall** - provides a complete listing of all residences with pagination.  In game, there will be six (6) residences per page and in console, there will be twenty (20) residences per page.  Each will show Page # of ### at the top of each page.  
**res removeworld [_WorldName_] - removes all residences from defined world.  
  
  
## **Area Commands**  
Area commands are used to mark sections of a residence and name them.  For example, if you have a Super Store with multiple departments, you could create the residence named SuperStore and use the **/res area add SuperStore FoodDept** to show where the food department is within the residence.  
You must first select the Primary and Secondary coordinates for the area being **added **or **replaced**.  You are charged for creating areas within a residence.  
  
**/res area add** [_ResidenceName_] [_AreaName_] - adds an area to the residence.  Cannot overlap more than one residence.  
**/res area list** [_ResidenceName_] [_PageNumber_] - lists all area names for the residence.  Paging is available if more than 6 areas are defined.  
**/res area listall** [_ResidenceName_] [_PageNumber_] - lists all Area Names, coordinates and size for the residence.  Paging is available if more than 6 areas are define.  
**/res area remove** [_ResidenceName_] [_AreaName_] - removes/deletes an Area Name from the residence.  
**/res renamearea** [_ResidenceName_] [_oldAreaName_] [_newAreaName_] - renames an existing area of a residence to a new name.  
**/res area replace** [_ResidenceName_] [_AreaName_] - replaces an existing Area Name with a new Area Name for the new coordinates.  