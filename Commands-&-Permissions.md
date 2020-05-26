All commands and permissions for the DKPerms plugin.

### Group commands

`` /perms group <name> ``

| SubCommand| Description|
| --------- | --- |
|``create`` | Creates a new permission group.
|``delete`` | Delete a permission group.
|``setDefault <true/false>``| Set a group as default.
|``setTeam <true/false>``| Mark a group as a team group.
|``setDescription <descriptino>``| Set a description to a group.
|``setPriority <priority>``| Set the priority of the permission group.
|``setPrefix <prefix>``| Set the prefix of a group.
|``setDisplay <display>``| Set the chat format of a group.
|``setColor <Color>``| Set the color of a group.
|``implementation set <group> {time} {unit}``| Set a group to another group.
|``implementation add <group> {time} {unit}``| Add a group to another group.
|``implementation remove <group>``| Remove a group from another group.
|``implementation remove <group>``| List all users in this group.


### User commands

`` /perms user <name> ``

| SubCommand| Description|
| --------- | --- |
|``group set <group> {time} {unit}`` | Set a permission group to a player.
|``group add <group> {time} {unit}`` | Add a permission group to a player.
|``group remove <group> `` | Remove a permission from a player.

### Permission commands

`` /perms group <group>  `` -> Edit permissions of a group.

`` /perms user <name>  `` -> Edit permissions of a player.

| SubCommand| Description|
| --- |--- |
| add <permission> {world} {time} {unit} |Add a permission to a group or player. |
| add server <server> <permission> {world} {time} {unit} |Add a permission to a group or player on a specified servers. |
| add group <serverGroup> <permission> {world} {time} {unit} |Add a permission to a group or player on a specified server groups. |
| remove <permission> |Remove a global permission from a group or player. |
| remove server <server> <permission> |Remove a permission from a group or player on a specified server.  |
| remove group <serverGroup> <permission> |Remove a permission from a group or player on a specified server group. |
| clearall | Clear all permissions from a group or player. |
| clear {world} |Clear all global permissions from a group or player. |
| clear server <server> {world} |Clear all permissions from a player on a specified server. |
| clear group <servergroup> {world}##  |Clear all permissions from a player on a specified server group.|

### Rank commands

This command is only for chaning ranks of players.

| Command| Permission|Description|
| --------- | --- | --- |
|``/rank`` | dkperms.rank.see | Shows his ranks.
|``/rank <player>`` | dkperms.rank.see.other | Shows ranks of a player.
|``/rank <player> set/add/remove <group> {time} {unit} `` | dkperms.rank.change | Change ranks of a player.

### Permissions

| Permission| Description|
| --------- | --- |
|``dkperms.admin`` | Gives access to the /perm command
|``dkperms.rank.change.[rank]`` | Gives access to use a permission group (Only in /rank)
|``dkperms.rank.change.all`` | Gives access to all permission groups 
|``dkperms.chat.color`` | Use colors in chat |