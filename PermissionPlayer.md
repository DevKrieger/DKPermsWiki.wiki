The PermissionPlayer is the main object of DKPerms, you can get information from this player or interact with him.

### Index
* [Get a player](#Get-a-player)
* [Simple getter](#Simple-getter)
* [Permissions](#Permissions)
* [Groups](#Properties)

***

### Get a player
Get information from a player.
```
//Get a player by his name
PermissionPlayer player = PermissionPlayerManager.getInstance().getPermissionPlayer("Dkrieger");

//Get a player by his uuid
PermissionPlayer player = PermissionPlayerManager.getInstance().getPermissionPlayer(uuid);
```

***

### Simple getter
```
String#player.getName(); //Returns the name of the player

UUID#player.getUUID(); //Returns the uuid of the player

Integer#player.getID(); //Returns the id of the player

PermissionGroup#player.getHighestGroup(); //Returns the group with the highest priority

Integer#player.getJoinPower(); ///Returns the join power of the player

PlayerDesign#player.getPlayerDesign(); ///Returns the design (prefix, suffix etc.) of the player

Boolean#player.isInGroup("Admin"); //Returns if the player is in a group

```

***

### Permissions
Manage permissions of a player.
```
List<PermissionEntity>#player.getPermissions("Server-1","World"); //Get permissions of a player
List<PermissionEntity>#player.getAllPermissions("Server-1","World"); //Get permissions of a player ans also group permissions.


Boolean#player.hasPermission("permission","Server-1","World"); // Check if a player has a permission

Void#player.addPermission("permission","World-1",10,TimeUnit.DAYS); // Add a gloabl permission to a player

Void#player.addServerPermission("Lobby-1","permission","World-1",10,TimeUnit.DAYS); // Add a server permission to a player

Void#player.addServerGroupPermission("Lobby","permission","World-1",10,TimeUnit.DAYS); // Add a server group permission to a 
player. 


Void#player.removePermission("permission"); // Remove a globalpermission from a player

Void#player.removeServerPermission("Lobby-1","permission","World-1"); // Remove a server permission from a player

Void#player.removeServerGroupPermission("Lobby","permission","World-1"); // Remove a server group permission from a player


Void#player.clearAllPermissions(); //Clear all permissions of a player.

Void#player.clearPermissions("World"); //Clear all global permissions of a player.

Void#player.clearServerPermissions("Lobby-1-","World"); //Clear all server permissions of a player.

Void#player.clearServerGroupPermissions("Lobby-","World"); //Clear all server group permissions of a player.
```

### Groups
Manage groups of a player.
```
List<PermissionGroup>#player.getGroups(); // Returns all groups of a player

List<PermissionGroup>#player.getSortedGroups(); // Returns all groups sorted by priority of a player

Boolean#player.isInGroup(group,10,TimeUnit.DAYS); // Check if a player is in a group


Void#player.setGroup(group,10,TimeUnit.DAYS); // Set a player to a permission group

Void#player.addGroup(group,10,TimeUnit.DAYS); // Add a player to a permission group

Void#player.removeGroup(group); // remove a permission group from a player
```