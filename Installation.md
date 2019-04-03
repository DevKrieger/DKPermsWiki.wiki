Official installation guide for DKPerms.

You are able to install optional extensions for other cool features, [See here](Official-Extensions) for more information about extensions.

If you have installation problems or something is not working, contact our [support.](https://github.com/DevKrieger/DKPermsWiki/wiki/Support)


***


### Compatibility
DKPerms supports minecraft 1.8 and newer versions and is compatible with this platforms:
* Bukkit/Spigot server
* BungeeCord networks
* CloudNet multi proxy networks (BungeeCord proxy)

If you need another platform, create a suggestion.

***

### Requirements
DKPerms required only Java 8.

If you are using a BungeeCord network you will also need a external remote database.

***

### Spigot (Single server)
1. Download DKPerms from our [SpigotMc page](https://www.spigotmc.org/resources/dkperms-permissionsystem-mysql-yaml-bukkit-bungeecord-german-english.58810/).
1. Put DKPerms in your plugin folder.
1. Start your server.
1. Select a database (For single server we recommend SQLite).
1. Configure other possible options in the config, [see here](https://github.com/DevKrieger/DKPermsWiki/wiki/Configuration).
1. Install optional extension, [see here](https://github.com/DevKrieger/DKPermsWiki/wiki/extensions).
1. Start your server.
1. Import permissions from other permissionsystems (optional), [see here]()
1. Setup your permissions via commands

***

### BungeeCord (Network)
1. Download DKPerms from our [SpigotMc page](https://www.spigotmc.org/resources/dkperms-permissionsystem-mysql-yaml-bukkit-bungeecord-german-english.58810/).
1. Put DKPerms in your plugin folder.
1. Start your server.
1. Select a database (On Bungeecord ist only MySQL/MariaDB supported), [see here](https://github.com/DevKrieger/DKPermsWiki/wiki/Storage-setup).
1. Configure other possible options in the config, [see here](https://github.com/DevKrieger/DKPermsWiki/wiki/Configuration).
1. Install optional extension, [see here](https://github.com/DevKrieger/DKPermsWiki/wiki/extensions).
1. Start your server.
1. Import permissions from other permissionsystems (optional), [see here]()
1. Setup your permissions via commands

#### Spigot server on a bungeecord network
1. Follow the steps from the bungeecord installation and connect the plugin to the same database.
1. Start your server, the plugin will automatically connect to the bungeecord server and synchronising your network.
