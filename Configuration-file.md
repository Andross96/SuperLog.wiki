Config.yml:
```
##########################################################
# +————————————————————————————————————————————————————+ #
# |——————————     SUPERLOG CONFIGURATION     ——————————| #
# |——————————————————      v1        ——————————————————| #
# +————————————————————————————————————————————————————+ #
# |         For any bug/questions/suggestions:         | #
# |               visit the main thread.               | #
# +————————————————————————————————————————————————————+ #
##########################################################
# Permissions list:
#  - superlog.* : give all the permission listed above
#  - superlog.getlogs : get logs messages in game
#  - superlog.commands.*: access to all commands
#     - superlog.commands.access: access to /log command
#     - superlog.commands.live: access to /log live command
#     - superlog.commands.reload: access to /log reload command
#     - superlog.commands.save: access to /log save command

# +————————————————————————————————————+ #
# |————        Configuration       ————| #
# +————————————————————————————————————+ #
version: 1

# Language file (without .yml extension)
language: lang-en

# Setting the delay between saving logs in files (in seconds). 
# 0 to instant save logs (use a bit more ressources). Default: 300 (=5min)
# Tip: The more you have activities on your server, the more often you should save logs
save-delay: 300

# This is how the date appear in logs.
# You can format your own. Examples: https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html
date-format: dd/MM/yy HH:mm:ss

# Direct path format where logs will be saved
# '{TYPE}' will be replaced by 'playerEvent', 'blockEvent' or 'server'
# '{DAY}' will be replaced with day, '{MONTH}' with month and '{YEAR}' with year
# Default example: 'player_10-03-19.log'
# //// OPTIONS: \\\\
#  -> You can log everything in the same file, by setting the format only with the type: '{TYPE}.log'
#  -> By adding {EVENT} in the format, it will save every events in differents files
logsSavingFilesFormat: '{TYPE}_{DAY}-{MONTH}-{YEAR}.log'

# Send message in console and/or to players when logs are written in files
# False the last option to disable the message if there is no updates
logsMessageSendToConsole: true
logsMessageSendInGame: false
logsMessageSendIfNoUpdate: false

# Send message ingame (to players which have the permission superlog.getlogs) 
# when a player used one of those commands (starts with backslash '/')
# To deactivate this option, leave this option blank
# To log all commands, set '*'
logsCommands: 
  - /teleport
  - /gamemode
  - /god


# +————————————————————————————————————+ #
# |————         PlayerEvent        ————| #
# +————————————————————————————————————+ #
# When a player join the server
PlayerJoinEvent: false

# When a player quit the server
PlayerQuitEvent: false

# When a player is sending a message in chat (not a command)
AsyncPlayerChatEvent: false

# When a player enter a command in chat
# ignore-command-list contains list of command (with backslash '/') which will not be logged
PlayerCommandPreprocessEvent:
  enabled: false
  ignored-commands: 
    - /login
    
# When a player died
EntityDeathEvent: false
  
# When a player is kicked
PlayerKickEvent: false

# When a player is teleported
PlayerTeleportEvent: false

# When a player left or right click on a block
# Interactions list contains Material (blocks) name, case sensitive, from:
# https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
PlayerInteractEvent:
  enabled: false
  rightClickInteractions: 
    - CHEST
    - ENCHANTMENT_TABLE
  leftClickInteractions:
    - WALL_SIGN
    - SPAWNER

# When a player right click on an entity
# Interactions list contains EntityType (entities) name, case sensitive, from:
# https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html
# Don't forget that PlayerInteractEntityEvent is only a right click event
PlayerInteractEntityEvent:
  enabled: false
  interactions: 
    - VILLAGER


# +————————————————————————————————————+ #
# |————          BlocEvent         ————| #
# +————————————————————————————————————+ #
# Set '*' to include all blocks
# List of blocks: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
BlockBreakEvent: 
  enabled: false
  logged-blocks:
    - '*'
  ignored-blocks: 
    - STONE
    - DIRT
    - GRASS

BlockPlaceEvent: 
  enabled: false
  logged-blocks:
    - '*'
  ignored-blocks: 
    - STONE
    - DIRT


# +————————————————————————————————————+ #
# |————         ServerEvent        ————| #
# +————————————————————————————————————+ #
ServerStart: false
ServerStop: false

```

## language _(String)_
_Language file used by the plugin._
* **Values:** lang-en,lang-fr
* **Default value:** ```lang-en```
***
## save-delay _(Integer)_
_Delay between saving logs in files (in seconds). Must be a positive value (greater then 0)._

_If set on 0, the plugin will not cache the logs anymore and will save in files at each event (use a bit more ressources)_
* **Examples:** any numeric (non-decimal) characters: 300,599 etc.
* **Default value:** ```300```
***
## date-format _(Date)_
_The date format used when saving logs in files._
* **Examples:**
  * ```dd/MM/yy HH:mm:ss``` will show date in logs like this: ```[05/03/2019 16:36:50]```
  * ```MM/dd HH:mm:ss:SSS``` will be: ```[03/05 16:36:50:489]```
  * make your own: https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html
* **Default value:** ```dd/MM/yy HH:mm:ss```
***
## logsSavingFilesFormat _(String)_
_The file name format._
* **Variables:**
  *  * {TYPE}: will be replaced by log type (playerEvent, blockEvent or server)
  *  * {DAY}: will be replaced by the day _(e.g: 15)_
  *  * {MONTH}: will be replaced by month _(e.g: 03)_
  *  * {YEAR}: will be replaced by the year _(e.g: 19)_
* **Examples:**
  *  * ```{DAY}.{MONTH}.{YEAR}-{TYPE}.log``` will save file like: ```15.03.19-blockEvent.log```
  *  * Default: ```{TYPE}_{DAY}-{MONTH}-{YEAR}.log``` will save file like: ```playerEvent_15-03-19.log```
***
**logsSendToConsole** _(Boolean)_: send message to console when logs are written in files. _Default: ```true```_
***
**logsSendInGame** _(Boolean)_: send message to players in game when logs are written in files. Need permission: ```superlog.getlogs```. _Default: ```false```_
***
**logsSendIfNoUpdate** _(Boolean)_: if true, messages will be send even if there is no new logs. _Default: ```false```_
***
## logsCommands _(List)_
_List of commands, with backslash at the begin for each commands. When a player in game enter one of those command, players with permission ```superlog.getlogs``` will be alerted. Leave it blank to deactivate this option._
* **Examples**: 
```
- /teleport
- /op
```
```
```
* **Default value:**
```
- /teleport
- /gamemode
- /god
```
***

**All events logs are written this way:** ```[DATE][EVENTNAME]: Log```

## PlayerEvents _(Boolean)_
_Default value for all: true_

**PlayerJoinEvent**: _when a player join the server_
  * **Value saved:** player name
  * **Example log:** ```_Andross joined the game.```

**PlayerQuitEvent**: _when a player quit the server_
  * **Value saved:** player name
  * **Example log:** ```_Andross left the game.```

**AsyncPlayerChatEvent**: _when a player send a message in general chat_
  * **Values saved:** player name, message
  * **Example log:** ```_Andross >> Hello World!```

**PlayerCommandPreprocessEvent**: _when a player send a command (valid/existant/with or without permissions)_
  * **Values saved:** player name, command
  * **Example log:** ```Player _Andross used command: /helloworld```
  * **enabled** _(Boolean)_: if event logging is enabled
  * **ignored-commands** _(List)_: list of command (with backslash '/') which will be ignored (not be logged into files)
  * *  Syntax: same as "logsCommands" option, described upper.
  * *  Default: ```- /login```

**EntityDeathEvent**: _when a player died_
  * **Values saved:** player name, location
  * **Example log:** ```Player _Andross died: world; x: 150; y: 80; z: 150```

**PlayerKickEvent**: _when a player is kicked_
  * **Values saved:** player name, kick message
  * **Example log:** ```Player _Andross kicked for Hello World!```

**PlayerTeleportEvent**: _when a player is teleported_
  * **Values saved:** player name, location from, location to
  * **Example log:** ```Player _Andross teleported from: world; x: 150; y: 80; z: 150; to: world; x: 300; y: 80; z: 300```

**PlayerInteractEvent**: _when a player use left or right click on block_
  * **Values saved:** player name, block name, location
  * **Example log:** ```Player _Andross interacted with a block SIGN on: world; x: 150; y: 80; z: 150```
  * **enabled** _(Boolean)_: if event logging is enabled
  * **rightClickInteractions** _(List)_: list of logged blocks when player use a right click on it, case sensitive.
 
 * * !! It use Material names from Spigot, not Minecraft !! => List of possible blocks: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
  * * Default: ```- CHEST```
  * **leftClickInteractions** _(List)_: list of logged blocks when player use a left click on it, case sensitive.
  * * Default: 
```
- ITEM_FRAME
- SIGN
- WALL_SIGN
- SPAWNER
```

**PlayerInteractEntityEvent**: _when a player use right click on an entity_
  * **Values saved:** player name, entity name, location
  * **Example log:** ```Player _Andross interacted with an entity VILLAGER on: world; x: 150; y: 80; z: 150```
  * **enabled** _(Boolean)_: if event logging is enabled
  * **interactions** _(List)_: list of logged entities when player use a right click on it, case sensitive.
 
  * * !! It use EntityType names from Spigot, not Minecraft !! => List of possible entities: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html
  * * Default: ```- VILLAGER```
***
## BlockEvents _(Boolean)_
For both events: !! It use Material names from Spigot, not Minecraft !! => List of possible blocks: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html

**BlockBreakEvent**: _when a player breaks a block_
  * **Values saved:** Player name, block name, location (=world, x, y & z)
  * **Example log:** ```Player _Andross breaks COBBLESTONE on: world; x: 150; y: 80; z: 150```
  * **enabled** _(Boolean)_: if event logging is enabled. _Default: false_
  * **logged-blocks** _(List)_: list of logged blocks, case sensitive. String ```LogAllBlocks``` add all blocks.
  * **ignored-blocks** _(List)_: list of ignored blocks, case sensitive. String ```LogAllBlocks``` add all blocks.

**BlockPlaceEvent**: _when a player place a block_
  * **Values saved:** Player name, block name, location (=world, x, y & z)
  * **Example log:** ```Player _Andross place COBBLESTONE on: world; x: 150; y: 80; z: 150```
  * **enabled** _(Boolean)_: if event logging is enabled. _Default: false_
  * **logged-blocks** _(List)_: list of logged blocks, case sensitive. String ```LogAllBlocks``` add all blocks.
  * **ignored-blocks** _(List)_: list of ignored blocks, case sensitive. String ```LogAllBlocks``` add all blocks.
***
## ServerEvents _(Boolean)_
**ServerStart**: _when the server started (after 'DONE!' message)_
  * **Example log:** ```Server started```

**ServerStop**: _when the server stop_
  * **Example log:** ```Server stopped```