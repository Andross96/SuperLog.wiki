Config.yml:
```
##########################################################
# +————————————————————————————————————————————————————+ #
# |——————————     SUPERLOG CONFIGURATION     ——————————| #
# |——————————————————     v1         ——————————————————| #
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
#     - superlog.commands.reload: access to /log reload command
#     - superlog.commands.save: access to /log save command
#     - superlog.commands.toggle: access to /log toggle command

# +————————————————————————————————————+ #
# |————        Configuration       ————| #
# +————————————————————————————————————+ #
version: 1

# Setting the delay between saving logs in files (in seconds). 
# 0 to instant save logs (use a bit more ressources). Default: 300 (=5min)
# Tip: The more you have activities on your server, the more often you should save logs
save-delay: 300

# This is how the date appear in logs.
# You can format your own. Examples: https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html
date-format: dd/MM/yy HH:mm:ss

# Direct path format where logs will be saved
# '{TYPE}' will be replaced by 'player', 'block' or 'server'
# '{DAY}' will be replaced with day, '{MONTH}' with month and '{YEAR}' with year
# Default example: player_10-03-19.log
logsSavingFilesFormat: '{TYPE}_{DAY}-{MONTH}-{YEAR}.log'

# Send message in console and/or to players when logs are written in files
# False the last option to disable the message if there is no updates
logsSendToConsole: true
logsSendInGame: false
logsSendIfNoUpdate: false

# Send message ingame (to players which have the permission superlog.getlogs) 
# when a player used one of those commands (starts with backslash '/')
# To deactivate this option, leave this option blank
loggedCommands: 
  - /teleport
  - /gamemode
  - /god


# When a player join the server
PlayerJoinEvent: true

# When a player quit the server
PlayerQuitEvent: true

# When a player is sending a message in chat (not a command)
AsyncPlayerChatEvent: true

# When a player breaks a block
BlockBreakEvent: false

# When a player place a block
BlockPlaceEvent: false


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
## loggedCommands _(List)_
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