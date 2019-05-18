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
# +————————————————————————————————————+ #
# |————           General          ————| #
# +————————————————————————————————————+ #
messagePrefix: '&3&l[&e&lLOG&3&l] '
logsSaved: '&7Saved {OCCURRENCES} files.'
loggedCommandsFormat: '&7&l{PLAYER}&7 used: &e{COMMAND}'
noperm: '&cYou don''t have permission.'


# +————————————————————————————————————+ #
# |————           Events           ————| #
# +————————————————————————————————————+ #
# Events arguments have to be written all uppercase (e.g {PLAYERNAME})
PlayerJoinEvent: '{PLAYERNAME}[{IP}] joined.'
PlayerQuitEvent: '{PLAYERNAME}[{IP}] left.'
AsyncPlayerChatEvent: '{PLAYERNAME} >> {MESSAGE}'
BlockBreakEvent: '{PLAYERNAME} broke {BLOCKNAME} on: {LOCWORLD}; x: {LOCX}; y: {LOCY}; z: {LOCZ}'
BlockPlaceEvent: '{PLAYERNAME} placed {BLOCKNAME} on: {LOCWORLD}; x: {LOCX}; y: {LOCY}; z: {LOCZ}'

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
