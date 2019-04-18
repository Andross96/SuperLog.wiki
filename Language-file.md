lang-en.yml:
```
##########################################################
# +————————————————————————————————————————————————————+ #
# |——————————     SUPERLOG LANGUAGE FILE     ——————————| #
# |——————————————————      v1        ——————————————————| #
# +————————————————————————————————————————————————————+ #
# |         For any bug/questions/suggestions:         | #
# |               visit the main thread.               | #
# +————————————————————————————————————————————————————+ #
##########################################################
version: 1

# +————————————————————————————————————+ #
# |————           General          ————| #
# +————————————————————————————————————+ #
messagePrefix: '&3&l[&e&lLOG&3&l]'
logsSaved: '&7Saved {OCCURRENCES} files.'
logsCommandFormat: '&7&l{PLAYER}&7 used: &e{COMMAND}'
noperm: '&cYou don''t have permission.'


# +————————————————————————————————————+ #
# |————         PlayerEvent        ————| #
# +————————————————————————————————————+ #
PlayerJoinEvent: '{PLAYER}[{IP}] joined the game.'
PlayerQuitEvent: '{PLAYER}[{IP}] left the game.'
AsyncPlayerChatEvent: '{PLAYER} >> {MESSAGE}'
PlayerCommandPreprocessEvent: 'Player {PLAYER} used command: {COMMAND}'
EntityDeathEvent: 'Player {PLAYER} died: {WORLD}; x: {X}; y: {Y}; z: {Z}'
PlayerKickEvent: 'Player {PLAYER} kicked for {MESSAGE}'
PlayerTeleportEvent: 'Player {PLAYER} teleported from: {WORLD}; x: {X}; y: {Y}; z: {Z}; to: {WORLD2}; x: {X2}; y: {Y2}; z: {Z2}'
PlayerInteractEvent: 'Player {PLAYER} interacted with a block {BLOCK} on: {WORLD}; x: {X}; y: {Y}; z: {Z}'
PlayerInteractEntityEvent: 'Player {PLAYER} interacted with an entity {ENTITY} on: {WORLD}; x: {X}; y: {Y}; z: {Z}'


# +————————————————————————————————————+ #
# |————          BlocEvent         ————| #
# +————————————————————————————————————+ #
BlockBreakEvent: 'Player {PLAYER} breaks {BLOCK} on: {WORLD}; x: {X}; y: {Y}; z: {Z}'
BlockPlaceEvent: 'Player {PLAYER} placed {BLOCK} on: {WORLD}; x: {X}; y: {Y}; z: {Z}'


# +————————————————————————————————————+ #
# |————         ServerEvent        ————| #
# +————————————————————————————————————+ #
ServerStart: 'Server started'
ServerStop: 'Server stopped'

```

## General
* **version** : version checking
* **messagePrefix** : _prefix in chat for each SuperLog message_
  * **Default:** ```&3&l[&e&lLOG&3&l]```

* **logsSaved** : _logs saved message_
  * **Arguments:** 
    * ```{OCCURENCES}```: number of logs saved
  * **Default:** ```&7Saved {OCCURRENCES} occurrences in logs files.```

* **logsCommandFormat** : _the message received in game when a command listed in config.yml is used_
  * **Arguments:** 
    * ```{PLAYER}```: the player who used the command
    * ```{COMMAND}```: the command used
  * **Default:** ```&7&l{PLAYER}&7 used: &e{COMMAND}```

* **noperm** : _simple no permission message when a player tried to use an SuperLog command_
***
## PlayerEvents
* **PlayerJoinEvent** : _the message written in file './logs/player.txt' when the player join the server_
  * **Arguments:** 
    * ```{PLAYER}```: player name
    * ```{IP}```: player ip address
  * **Default:** ```{PLAYER}[{IP}] joined the game.```

* **PlayerQuitEvent** : _the message written in file './logs/player.txt' when the player quit the server_
  * **Arguments:** 
    * ```{PLAYER}```: player name
    * ```{IP}```: player ip address
  * **Default:** ```{PLAYER}[{IP}] left the game.```

* **AsyncPlayerChatEvent** : _the message written in file './logs/player.txt' when the player send a message in chat_
  * **Arguments:** 
    * ```{PLAYER}```: player name
    * ```{MESSAGE}```: message of the chat
  * **Default:** ```{PLAYER} >> {MESSAGE}```

* **PlayerCommandPreprocessEvent** : _the message written in file './logs/player.txt' when the player enter a command_
  * **Arguments:** 
    * ```{PLAYER}```: player name
    * ```{MESSAGE}```: command executed even if the command is valid/existant/with or without permission
  * **Default:** ```Player {PLAYER} used command: {COMMAND}```

* **EntityDeathEvent** : _the message written in file './logs/player.txt' when the player died_
  * **Arguments:** 
    * ```{PLAYER}```: player name
    * Coords: location
  * **Default:** ```Player {PLAYER} died: {WORLD}; x: {X}; y: {Y}; z: {Z}```

* **PlayerKickEvent** : _the message written in file './logs/player.txt' when the player is kicked_
  * **Arguments:** 
    * ```{PLAYER}```: player name
    * ```{MESSAGE}```: kick message
  * **Default:** ```Player {PLAYER} kicked for {MESSAGE}```

* **PlayerTeleportEvent** : _the message written in file './logs/player.txt' when the player teleported_
  * **Arguments:** 
    * ```{PLAYER}```: player name
    * Coords: location from
    * Coords2: location to
  * **Default:** ```Player {PLAYER} teleported from: {WORLD}; x: {X}; y: {Y}; z: {Z}; to: {WORLD2}; x: {X2}; y: {Y2}; z: {Z2}```

* **PlayerInteractEvent** : _the message written in file './logs/player.txt' when the player use left or right click on a block_
  * **Arguments:** 
    * ```{PLAYER}```: player name
    * ```{MESSAGE}```: block name
    * Coords: location of the block
  * **Default:** ```Player {PLAYER} interacted with a block {BLOCK} on: {WORLD}; x: {X}; y: {Y}; z: {Z}```


* **PlayerInteractEntityEvent** : _the message written in file './logs/player.txt' when the player use right click on a entity_
  * **Arguments:** 
    * ```{PLAYER}```: player name
    * ```{MESSAGE}```: block name
    * Coords: location of the block
  * **Default:** ```Player {PLAYER} interacted with an entity {ENTITY} on: {WORLD}; x: {X}; y: {Y}; z: {Z}```

***
## BlockEvents
* **BlockBreakEvent** : _the message written in file './logs/block.txt' when a player breaks a block_
  * **Arguments:** 
    * ```{PLAYER}```: the player who used the command
    * ```{ITEMNAME}```: name of the block
    * Coords: location of the block
  * **Default:** ```Player {PLAYER} breaks {BLOCK} on: {WORLD}; x: {X}; y: {Y}; z: {Z}```

* **BlockPlaceEvent** : _the message written in file './logs/block.txt' when a player places a block_
  * **Arguments:** 
    * ```{PLAYER}```: the player who used the command
    * ```{ITEMNAME}```: name of the block
    * Coords: location of the block
  * **Default:** ```Player {PLAYER} placed {BLOCK} on: {WORLD}; x: {X}; y: {Y}; z: {Z}```
***
## ServerEvents
* **ServerStart** : _the message written in file './logs/server.txt' when the server start_
  * **Default:** ```Server started```

* **ServerStop** : _the message written in file './logs/server.txt' when the server stop_
  * **Default:** ```Server stopped```
