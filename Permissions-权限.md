## Permissions
以下列表所包含的权限，将会允许拥有该权限的玩家使用对应的插件功能。<br/>
比如，玩家bluesadi拥有 residence.command.list.others 权限，他就可以输入 /res listall 指令查看所有玩家的领地。<br/>
如果玩家拥有residence拥有 residence.* 权限,则等同于拥有所有以residence开头的权限。<br/>
如果玩家拥有 -residence.admin.* 将不能使用任何管理员命令。<br/>

**residence.group.[groupname]** - 定义玩家所在的Residence权限组。<br/>
**residence.command.[commandName]** - 允许玩家使用某个特定的指令，默认允许玩家使用Residence所有非管理员指令。在权限前加上负号则代表禁止玩家使用某指令。<br/>
**residence.command.list.others** - 允许玩家查看其他玩家的领地列表。<br/>
**residence.flag.[flag]** - 允许玩家使用某个已经关闭的标志(flag)<br/>
**residence.worldguard.[worldRegionName]** - 允许在WorldGuard区域内创建领地。<br/>
**residence.max.subzones.[number]** - 定义玩家可拥有的最大子领地数量。<br/>
**residence.max.subzonedepth.[number]** - 定义玩家创建的子领地的最大深度。<br/>
**residence.max.rents.[number]** - 定义玩家可拥有的最大租借领地的数量。<br/>
**residence.max.res.[number]** - 定义玩家可拥有的最大领地数量。<br/>
**residence.max.res.unlimited** - (OP) 允许玩家拥有无限个领地。<br/>
**residence.max.rents.unlimited** - (OP) 允许玩家拥有无限个租用的领地。<br/>
**residence.max.subzones.unlimited** - (OP) 允许玩家拥有无限个子领地。<br/>
**residence.max.subzonedepth.unlimited** - (OP) 允许玩家的子领地不限制最大深度。<br/>
**residence.buy** - 允许玩家购买领地。 (optional if group does not have CanBuy: true).<br/>
**residence.sell** - 允许玩家出售领地。 (optional if group does not have CanSell: true).<br/>
**residence.admin** - (OP) 管理员权限，可以使用 /resadmin 指令.<br/>
**residence.topadmin** - (OP) 最高管理员权限，可以使用 /resreload 和 /resload 指令重载插件。<br/>
**residence.admin.tp** - (OP) overrides the tp flag.<br/>
**residence.admin.move** - (OP) override the move flag.<br/>
**residence.create** - (Default) 允许玩家创建领地。<br/>
**residence.select** - (Default) 允许玩家选择区域。<br/>
**residence.nofly.bypass** - (OP) 无视禁止飞行。<br/>
**residence.itempickup.bypass** - (OP) 无视领地的掉落保护。 <br/>
**residence.delete** - (Default) 允许删除你自己的领地。<br/>
**residence.delete.subzone** - (Default) 允许删除你自己的子领地。<br/>
**residence.rename** - (Default) 允许为领地改名。<br/>
**residence.create.subzone** - (Default) 允许创建子领地。<br/>
**residence.expand** - (Default) 允许扩张领地。<br/>
**residence.expand.subzone** - (Default) 允许扩张子领地。<br/>
**residence.contract** - (Default) allows contracting/shrinking a residence you own.<br/>
**residence.contract.subzone** - (Default) allows contracting/shrinking a subzone you own.<br/>
**residence.resize** - (Default) allows resizing a residence you own.<br/>
**residence.versioncheck** - (OP) displays notice if a new version exists after connecting.<br/>
**residence.nofly.bypass** - (OP) Bypasses nofly flag in residence.<br/>
**residence.flag.command.bypass** - (OP) Bypasses command flag in residence.<br/>
**residence.select.auto.others** - (OP) Allows turning on auto selection for other players.<br/>
**residence.chatcolor** - (Default) Allows changing a residence chat color.<br/>
**residence.chatprefix** - (OP) Allows changing a residence chat prefix.<br/>
**residence.chatkick** - (Default) Allows kicking players from a residence chat.<br/>
**residence.compass** - (Default) Allows setting compass pointer to a residence.<br/>
**residence.randomtp** - (Default) Allows using the /res rt command to random teleport to another location in the world.<br/>
**residence.bypass.build** - Bypasses build false flag.<br/>
**residence.bypass.destroy** - Bypasses destroy false flag.<br/>
**residence.bypass.ignorey** - Bypassess ignoreY setting in config.yml file and allows player to select a custom area.<br/>
**residence.bypass.ignoreyinsubzone** - Bypassess IgnoreYInSubzone setting in config.yml file and allows player to select a custom area inside existing residence.<br/>
**residence.backup** - allows to setting the backup flag.<br/>
**residence.cleanbypass** - prevents players residence being removed on automatic cleaning when player has not logged in for xx days.<br/>
**residence.market.evict** - allows evicting players from a residence by force.<br/>
**residence.tpdelaybypass** - allows to bypass tp delay to residence<br/>
**residence.randomtp.delaybypass** - allows to bypass random tp delay<br/>
**residence.randomtp.cooldownbypass** - allows to bypass random tp cooldown <br/>
**residence.command.message.enter** - allows to modify enter message <br/>
**residence.command.message.leave** - allows to modify leave message <br/>
**residence.command.message.enter.remove** - allows toremove enter message <br/>
**residence.command.message.leave.remove** - allows to remove leave meesage<br/>
