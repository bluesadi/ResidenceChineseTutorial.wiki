## Permissions
以下列表所包含的权限，将会允许拥有该权限的玩家使用对应的插件功能。<br/>
比如，玩家bluesadi拥有 residence.command.list.others 权限，他就可以输入 /res listall 指令查看所有玩家的领地。<br/>
如果玩家拥有residence拥有 residence.* 权限,则等同于拥有所有以residence开头的权限。<br/>
如果玩家拥有 -residence.admin.* 将不能使用任何管理员命令。<br/>

**residence.group.[groupname]** - defines players residence group from groups.yml file.
**residence.command.[commandName]** - allows usage of particular command. By default access to all residence commands are given to all players. Negating a permission, placing a dash (-) before the permission) prevents players from using that command.
**residence.command.list.others** - allows player to see other player residence list.
**residence.flag.[flag]** - allows player to use particular flag even if its disabled in flag.yml file.
**residence.worldguard.[worldRegionName]** - allows creating residence intercepting with defined worldguard region.
**residence.max.subzones.[number]** - defines the maximum subzones a player can have.
**residence.max.subzonedepth.[number]** - defines the maximum depth players are allowed to be in a residence subzone. This setting could allow players at level 60 (y) and still have other levels below it, but restricting access.
residence.max.rents.[number] - defines the maximum number of rented places a player can have.
residence.max.res.[number] - defines the maximum number of residences a player can have.
residence.max.res.unlimited - (OP) allows to have unlimited residences residence.max.rents.unlimited - (OP) allows to have unlimited rents residence.max.subzones.unlimited - (OP) allows to have unlimited subzones residence.max.subzonedepth.unlimited - (OP) allows to have unlimited subzonedepth residence.buy - allows a player to buy a residence (optional if group does not have CanBuy: true).
residence.sell - allows a player to sell a residence (optional if group does not have CanSell: true).
residence.admin - (OP) grants access to /resadmin commands. The resadmin commands should be reserved for administrators.
residence.topadmin - (OP) grants access to /resreload and /resload commands to reload configuration changes.
residence.admin.tp - (OP) overrides the tp flag.
residence.admin.move - (OP) override the move flag.
residence.create - (Default) grants access to create residences.
residence.select - (Default) grants access to select an area to make residences.
residence.nofly.bypass - (OP) Bypasses nofly in residence.
residence.itempickup.bypass - (OP) Bypasses itempickup protection in residence. residence.delete - (Default) allows deleting a residence you own.
residence.delete.subzone - (Default) allows deleting a subzone you own.
residence.rename - (Default) Allows renaming residences.
residence.create.subzone - (Default) allows creating subzone in a residence/subzone you own.
residence.expand - (Default) allows expanding a residence you own.
residence.expand.subzone - (Default) allows expanding a subzone you own.
residence.contract - (Default) allows contracting/shrinking a residence you own.
residence.contract.subzone - (Default) allows contracting/shrinking a subzone you own.
residence.resize - (Default) allows resizing a residence you own.
residence.versioncheck - (OP) displays notice if a new version exists after connecting.
residence.nofly.bypass - (OP) Bypasses nofly flag in residence.
residence.flag.command.bypass - (OP) Bypasses command flag in residence.
residence.select.auto.others - (OP) Allows turning on auto selection for other players.
residence.chatcolor - (Default) Allows changing a residence chat color.
residence.chatprefix - (OP) Allows changing a residence chat prefix.
residence.chatkick - (Default) Allows kicking players from a residence chat.
residence.compass - (Default) Allows setting compass pointer to a residence.
residence.randomtp - (Default) Allows using the /res rt command to random teleport to another location in the world.
residence.bypass.build - Bypasses build false flag.
residence.bypass.destroy - Bypasses destroy false flag.
residence.bypass.ignorey - Bypassess ignoreY setting in config.yml file and allows player to select a custom area.
residence.bypass.ignoreyinsubzone - Bypassess IgnoreYInSubzone setting in config.yml file and allows player to select a custom area inside existing residence.
residence.backup - allows to setting the backup flag.
residence.cleanbypass - prevents players residence being removed on automatic cleaning when player has not logged in for xx days.
residence.market.evict - allows evicting players from a residence by force.
residence.tpdelaybypass - allows to bypass tp delay to residence residence.randomtp.delaybypass - allows to bypass random tp delay residence.randomtp.cooldownbypass - allows to bypass random tp cooldown residence.command.message.enter - allows to modify enter message residence.command.message.leave - allows to modify leave message residence.command.message.enter.remove - allows toremove enter message residence.command.message.leave.remove - allows to remove leave meesage
