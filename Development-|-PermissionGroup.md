The PermissionGroup is the group object of DKPerms, you can get information from every group or change something.

### Index
* [Get a player](#Get-a-player)
* [Simple getter](#Simple-getter)
* [Permissions](#Permissions)
* [Groups](#Properties)

***

### Get a Group
Load a permission group.
```
//Get a group by his name
PermissionGroup group = PermissionGroupManager.getInstance().getPermissionPlayer("Admin");

//Get a group by his uuid
PermissionGroup group = PermissionGroupManager.getInstance().getPermissionPlayer(uuid);

//Returns all default groups
List<PermissionGroup> groups = PermissionGroupManager.getInstance().getdefaultGroups();

//Returns the default group with the highest priority. 
PermissionGroup group = PermissionGroupManager.getInstance().getHighestDefaultGroup();


```

***

### Simple getter
```
String#group.getName(); //Returns the name of the group

UUID#group.getUUID(); //Returns the uuid of the group

Integer#group.getID(); //Returns the id of the group

String#group.getDescription(); //Returns the description of the group

Integer#group.getJoinPower(); ///Returns the join power of the group

Integer#group.getPriority(); ///Returns the priority of the group

PlayerDesign#group.getPlayerDesign(); ///Returns the design (prefix, suffix etc.) of the group.

Boolean#group.isInGroup("Admin"); //Returns if the group is in another group

Boolean#group.isTeam(); //Returns if the group is a team group.

Boolean#group.isDefault(); //Returns if the group is a default group.

```

***

### Permissions
Manage permissions of a group.
```
List<PermissionEntity>#group.getPermissions("Server-1","World"); //Get permissions of a group
List<PermissionEntity>#group.getAllPermissions("Server-1","World"); //Get permissions of a groupans also group permissions.


Boolean#group.hasPermission("permission","Server-1","World"); // Check if a grouphas a permission

Void#group.addPermission("permission","World-1",10,TimeUnit.DAYS); // Add a gloabl permission to a player

Void#group.addServerPermission("Lobby-1","permission","World-1",10,TimeUnit.DAYS); // Add a server permission to a group

Void#group.addServerGroupPermission("Lobby","permission","World-1",10,TimeUnit.DAYS); // Add a server group permission to a group


Void#group.removePermission("permission"); // Remove a globalpermission from a group

Void#group.removeServerPermission("Lobby-1","permission","World-1"); // Remove a server permission from a group

Void#group.removeServerGroupPermission("Lobby","permission","World-1"); // Remove a server group permission from a group


Void#group.clearAllPermissions(); //Clear all permissions of a group

Void#group.clearPermissions("World"); //Clear all global permissions of a group

Void#group.clearServerPermissions("Lobby-1-","World"); //Clear all server permissions of a group

Void#group.clearServerGroupPermissions("Lobby-","World"); //Clear all server group permissions of a group
```

### Groups
Manage groups of a player.
```
List<PermissionGroup>#group.getGroups(); // Returns all groups of a group

List<PermissionGroup>#group.getSortedGroups(); // Returns all groups sorted by priority of a group

Boolean#group.isInGroup(group,10,TimeUnit.DAYS); // Check if a player is in a group


Void#group.setGroup(group,10,TimeUnit.DAYS); // Set a player to a permission group

Void#group.addGroup(group,10,TimeUnit.DAYS); // Add a player to a permission group

Void#group.removeGroup(group); // remove a permission group from a group
```