### 开发者API
Residence最新的开发版本包括一个开发者API，其形式是能够添加和处理你自己的标志(flags)，以及支持一些自定义Bukkit事件。我将会在该教程为Residence附属插件的开发者提供更多帮助。此外，如果你需要一个Residence的API目前还不提供的函数，请将你的需求发布至Residence在SpigotMC上的帖子，我将会尝试添加它。你可以在下载界面找到你所需要的文件。
### 添加你自己的标志
在阅读以下教程之前，我默认你对Bukkit的开发、如何添加依赖jar文件以及如何使用Bukkit提供的Listener类已经相当熟悉。<br/>
为了开始这个教程，假设我现在正在为Residence添加一个“build”标志。<br/>
**第一步:** 首先，将Residence.jar作为你插件的依赖文件。<br/>
**第二步:** 现在你需要告诉Residence:"build"是一个有效的标志,我们可以通过FlagPermissions类来达成这个目的:
```java
FlagPermissions.addFlag("build");
```
**第三步:** 现在我们需要真正执行这个标志了。为了添加“build”标志，我们需要将代码添加到一个名为onBlockPlace（）的Bukkit监听器方法中。首先，我们需要确定所放置的方块是否在领地内。我们可以通过尝试在方块放置位置获取有效的ClaimedResidence对象来实现：
```java
Location loc = event.getBlock().getLocation();
ClaimedResidence res = Residence.getResidenceManager().getByLoc(loc);
```
现在我们需要进行一个空指针检查：
```java
if(res!=null)
```
如果res字段为null，那么该位置不存在领地，如果res字段不为null，那么我们需要检查并查看该领地是否允许“build”标志。首先，我们需要获得Residences权限:
```java
ResidencePermissions perms = res.getPermisssions();
```
现在我们需要检查该领地是否允许放置方块，如果不允许，那么我们就取消这个事件
```java
String playerName = event.getPlayer().getName();
```
```java
boolean defaultValue = true;

boolean hasPermission = perms.playerHas(playerName, "build", defaultValue);

if(!hasPermission)
 event.setCancelled(true);
```
**第四步（可选）：** 如果你想让你的标志在整个世界有效（当不在领地内时），我们可以在res == null时进行不同的检查。首先，我们需要获取世界的权限列表（World permissions list）：
```java
String worldName = event.getBlock().getWorld().getName();
FlagPermissions perms = Residence.getWorldPermisssions(worldName);
```
然后使用与第三步中相同的方法playerHas()来检查这个标志：
```java
boolean hasPermission = perms.playerHas(playerName, "build", defaultValue);

if(!hasPermission)
  event.setCancelled(true);
```