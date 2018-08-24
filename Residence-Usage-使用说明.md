# **Command List**  
Full Command List and explanation on command usage described below. [ ] brackets indicate an additional argument to provide. Do not include the brackets themselves.  To run a command as admin, use **/resadmin** instead of **/res**

## **General Commands**  
**/res ?** [_pagenumber_] - displays help. Typing a number at the end moves to a different page. Defaults to page 1.  
**/resadmin** - use this instead of /res whenever you want to run something as admin.  

## **Selection Commands**  
**/res select** [_x y z_] - select a cuboid area to protect, using either the selection tool (wooden axe by default) or specifying X, Y, and Z as a distance on those axes from the center point where you are standing. Example: **/res select 10 5 10** would select an area of 21 wide x 11 high x 21 long which is double the selection size plus the one block you are standing on.  
**/res select chunk** - Select a whole chunk for protection. 
**/res select auto** - Starts automatic selection process.   
**/res select expand** [_amount_] - Expand selection in direction your looking.  
**/res select size** - show selected area size and cost.
**/res select shift** [_amount_] - Shift selection in direction your looking.  
**/res select vert** - expand selection from sky to bedrock.  
**/res select sky** - expand selection to sky.  
**/res select bedrock** - expand selection to bedrock.  
**/res select worldedit** - use an area defined by WorldEdit.  
**/res select coords** - shows selected coordinates.   
**/res select residence** - selects residence you currently are in. 

## **Creation Commands**  
**/res create** [_ResidenceName_] - create a residence. Use after you have selected the starting [x y z] and ending [x y z] points with the selection tool or /res select [x y z] command.  
**/res area** [_add_/_remove_/_replace_] [_areaID_] - Add or remove areas to the residence. These can overlap with areas of the same residence.  
**/res auto** [_ResidenceName_] [_radius_] - Creates a residence using the maximum allowable settings from the groups.yml file for MaxEastWest, MaxNorthSouth, MaxUpDown and MaxHeight values as the size of the residence.  
**/res remove** [_ResidenceName_] - remove a residence by name.  
**/res removeall** - remove all your residences.  
**/res setmain** [_ResidenceName_] - sets the residence to be the prefix of your chat indicating your main residence. NOTE. This feature should be enabled in config file under **Optimizations -> GlobalChat -> Enabled** section.  
**/res subzone** [_SubZoneName_] - create a subzone in your residence. You must be the owner to do this.  

## **Info Commands**  
**/res area list** [_residence_] - list areas within a residence.  
**/res area listall** [_residence_] - list areas and their coordinates for a residence.  
**/res current** - show residence you're currently in (since 2.3.3).  
**/res info**  - get info on a residence, leave off to view info on the one your standing in.  When standing in residence that include subzones, "Subzones in residence: ## (##)" will appear at the bottom.  This indicates how many subzones are in the residence and the (##) provides multilevel subzone counts.
**/res list** - list residences you own.  
**/res listall** - list all residences.  
**/res limits** - list all important limitations.  
**/res sublist** [_residence_] - list all subzones and their owners in current residence.  When standing in residence, the name does not need to be provided.  To page forward or back, use the Prev & Next links at the bottom.  Subzones are clickable to teleport player directly by clicking on the name in the results.  
**/res tool** - this provides the player with what the selection tool is to use for the plugin when marking the primary and secondary positions.  Two lines will be returned:  
**- Selection Tool:** WOOD_HOE (or some other tool)  
**- Info Tool:** STRING  This doesn't add any value to a player, if anything perhaps change it to Block ID: #0290. The # associated with the tool itself.  
**/res version** - list plugin version information.  

## **Utility Commands**  
**/res command** [_ResidenceName_] [_allow/block/list_] - another level of security to either allow or block the use of commands being used in a residence. Using the **/res command list** will show all commands allowed or blocked for the residence.  Seems that using **/res command list** is what needs to be typed to get the list.  That doesn't follow the parameters above or enable players to check commands on another residence without actually being there.  There is also no remove option which would be needed and validation shouldn't allow and block the same command (it currently does).  Having an option to see what commands are being validate against would be a bonus.  
**/res compass** [_ResidenceName_] - sets the compass to point to the residence.  If you are holding the compass, it will direct you back to your residence?  Or is this doing something completely different?    
**/res current** - tells you which residence you are standing in.  Similar to the **/res info**, but this only displays "You are standing in Residence MyResidenceName".  
**/res confirm** - this is used where some actions require a confirmation/approval to continue.  Very similar to if you delete a file in a computer, it will prompt you to confirm you want to delete it as the action cannot be reversed.  
**/res expand** [_amount_] - Expands existing residence you are standing in the direction you are facing by specified amount.  The same works for **/res select expand** [_amount_]  For multiple pages, click on Prev Page or Next Page.  
**/res contract** [_amount_] - Contracts existing residence you are standing in the direction you are facing by specified amount.  The same works for **/res select contract** [_amount_]  For multiple pages, click on Prev Page or Next Page. To teleport to a subzone, hover over name and click.  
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
