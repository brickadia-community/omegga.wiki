# Omegga API

The following fields, methods, and events are available to `omegga.plugin.js` plugins

* [Omegga API](#Omegga)
* [Player API](#Player)
* [BRS-JS SaveData](https://github.com/Meshiest/brs-js#save-object)

<a name="Omegga"></a>

## Omegga
**Kind**: global class

* [Omegga](#Omegga)
    * _instance_
        * [._tempSaveCounter](#Omegga+_tempSaveCounter)
        * [._tempSavePrefix](#Omegga+_tempSavePrefix)
        * [.players](#Omegga+players)
        * [.host](#Omegga+host)
        * [.version](#Omegga+version)
        * [.started](#Omegga+started)
        * [.starting](#Omegga+starting)
        * [.start()](#Omegga+start) ⇒ <code>Promise</code>
        * [.stop()](#Omegga+stop) ⇒ <code>Promise</code>
        * [.copyAuthFiles()](#Omegga+copyAuthFiles)
        * [.broadcast(...messages)](#Omegga+broadcast)
        * [.whisper(target, ...messages)](#Omegga+whisper)
        * [.getPlayers()](#Omegga+getPlayers) ⇒ <code>players</code>
        * [.getRoleSetup()](#Omegga+getRoleSetup) ⇒ <code>object</code>
        * [.getRoleAssignments()](#Omegga+getRoleAssignments) ⇒ <code>object</code>
        * [.getBanList()](#Omegga+getBanList) ⇒ <code>object</code>
        * [.getNameCache()](#Omegga+getNameCache) ⇒ <code>object</code>
        * [.getPlayer(arg)](#Omegga+getPlayer) ⇒ <code>Player</code>
        * [.getServerStatus()](#Omegga.getServerStatus) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getAllPlayerPositions()](#Omegga.getAllPlayerPositions) ⇒ <code>Array.&lt;Object&gt;</code>
        * [.getMinigames()](#Omegga.getMinigames) ⇒ <code>Array.&lt;Object&gt;</code>
        * [.findPlayerByName(name)](#Omegga+findPlayerByName) ⇒ <code>Player</code>
        * [.getHostId()](#Omegga+getHostId) ⇒ <code>String</code>
        * [.clearBricks(target, quiet)](#Omegga+clearBricks)
        * [.clearAllBricks(quiet)](#Omegga+clearAllBricks)
        * [.saveBricks(name)](#Omegga+saveBricks)
        * [.loadBricks(name)](#Omegga+loadBricks)
        * [.getSaves()](#Omegga+getSaves) ⇒ <code>Array.&lt;String&gt;</code>
        * [.getSavePath(name)](#Omegga+getSavePath) ⇒ <code>String</code>
        * [.writeSaveData(name, data)](#Omegga+writeSaveData)
        * [.readSaveData(name)](#Omegga+readSaveData) ⇒ <code>SaveData</code>
        * [.loadSaveData(data)](#Omegga+loadSaveData) ⇒ <code>Promise</code>
        * [.getSaveData()](#Omegga+getSaveData) ⇒ <code>Promise.&lt;SaveData&gt;</code>
    * _static_
        * [.log(...args)](#Omegga.log)
        * [.error(...args)](#Omegga.error)
        * [.warn(...args)](#Omegga.warn)
        * [.setTerminal(...term)](#Omegga.setTerminal)

<a name="Omegga+_tempSaveCounter"></a>

### omegga.\_tempSaveCounter
The save counter prevents omegga from saving over the same file

**Kind**: instance property of [<code>Omegga</code>](#Omegga)
<a name="Omegga+_tempSavePrefix"></a>

### omegga.\_tempSavePrefix
The save prefix is prepended to all temporary saves

**Kind**: instance property of [<code>Omegga</code>](#Omegga)
<a name="Omegga+players"></a>

### omegga.players
list of online players

**Kind**: instance property of [<code>Omegga</code>](#Omegga)
<a name="Omegga+host"></a>

### omegga.host
host player info `{id: uuid, name: player name}`

**Kind**: instance property of [<code>Omegga</code>](#Omegga)
<a name="Omegga+version"></a>

### omegga.version
current game version - may later be turned into CL#### versions

**Kind**: instance property of [<code>Omegga</code>](#Omegga)
<a name="Omegga+started"></a>

### omegga.started
whether server has started

**Kind**: instance property of [<code>Omegga</code>](#Omegga)
<a name="Omegga+starting"></a>

### omegga.starting
whether server is starting up

**Kind**: instance property of [<code>Omegga</code>](#Omegga)
<a name="Omegga+start"></a>

### omegga.start() ⇒ <code>Promise</code>
start webserver, load plugins, start the brickadia server
this should not be called by a plugin

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
<a name="Omegga+stop"></a>

### omegga.stop() ⇒ <code>Promise</code>
unload plugins and stop the server
this should not be called by a plugin

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
<a name="Omegga+copyAuthFiles"></a>

### omegga.copyAuthFiles()
Copies auth files from home config dir
this should never be called by a plugin

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
<a name="Omegga+broadcast"></a>

### omegga.broadcast(...messages)
broadcast messages to chat
messages are broken by new line
multiple arguments are additional lines
all messages longer than 512 characters are deleted automatically, though omegga wouldn't have sent them anyway

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| ...messages | <code>messages</code> | unescaped chat messages to send. may need to wrap messages with quotes |

<a name="Omegga+whisper"></a>

### omegga.whisper(target, ...messages)
whisper messages to a target
messages are broken by new line
multiple arguments are additional lines
all messages longer than 512 characters are deleted automatically, though omegga wouldn't have sent them anyway

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| target | <code>String, Object</code> | a player object or player identifier |
| ...messages | <code>messages</code> | unescaped chat messages to send. may need to wrap messages with quotes |

<a name="Omegga+getPlayers"></a>

### omegga.getPlayers() ⇒ <code>players</code>
get a list of players

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
**Returns**: <code>players</code> - - list of players {id: uuid, name: name} objects
<a name="Omegga+getRoleSetup"></a>

### omegga.getRoleSetup() ⇒ <code>object</code>
Get up-to-date role setup from RoleSetup.json

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
<a name="Omegga+getRoleAssignments"></a>

### omegga.getRoleAssignments() ⇒ <code>object</code>
Get up-to-date role assignments from RoleAssignment.json

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
<a name="Omegga+getBanList"></a>

### omegga.getBanList() ⇒ <code>object</code>
Get up-to-date ban list from BanList.json

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
<a name="Omegga+getNameCache"></a>

### omegga.getNameCache() ⇒ <code>object</code>
Get up-to-date name cache from PlayerNameCache.json

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
<a name="Omegga+getPlayer"></a>

### omegga.getPlayer(arg) ⇒ <code>Player</code>
find a player by name, id, controller, or state

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| arg | <code>String</code> | name, id, controller, or state |

<a name="Omegga+getServerStatus"></a>

### Omegga.getServerStatus() ⇒ <code>Promise.&lt;Object&gt;</code>
Get a server status object containing bricks, time, players, player ping, player roles, etc

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
**Returns**: <code>Promise.&lt;Object&gt;</code> - - Server Status
<a name="Omegga+getAllPlayerPositions"></a>

### Omegga.getAllPlayerPositions() ⇒ <code>Array.&lt;Object&gt;</code>
get every player's position and alive states

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
<a name="Omegga+getMinigames"></a>

### Omegga.getMinigames() ⇒ <code>Array.&lt;Object&gt;</code>
get all minigames and their players (and the player's teams)

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

<a name="Omegga+findPlayerByName"></a>

### omegga.findPlayerByName(name) ⇒ <code>Player</code>
find a player by rough name, prioritize exact matches and get fuzzier

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | player name, fuzzy |

<a name="Omegga+getHostId"></a>

### omegga.getHostId() ⇒ <code>String</code>
get the host's ID

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
**Returns**: <code>String</code> - - Host Id
<a name="Omegga+clearBricks"></a>

### omegga.clearBricks(target, quiet)
clear a user's bricks (by uuid, name, controller, or player object)

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| target | <code>String</code> \| <code>Object</code> |  | player or player identifier |
| quiet | <code>Boolean</code> | <code>false</code> | quietly clear bricks |

<a name="Omegga+clearAllBricks"></a>

### omegga.clearAllBricks(quiet)
Clear all bricks on the server

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| quiet | <code>Boolean</code> | <code>false</code> | quietly clear bricks |

<a name="Omegga+saveBricks"></a>

### omegga.saveBricks(name)
Save bricks under a name

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | save file name |

<a name="Omegga+loadBricks"></a>

### omegga.loadBricks(name)
Load bricks on the server

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | save name |
|  | <code>Number</code> | world X offset |
|  | <code>Number</code> | world Y offset |
|  | <code>Number</code> | world Z offset |
|  | <code>Boolean</code> | quiet mode |

<a name="Omegga+getSaves"></a>

### omegga.getSaves() ⇒ <code>Array.&lt;String&gt;</code>
get all saves in the save folder and child folders

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
<a name="Omegga+getSavePath"></a>

### omegga.getSavePath(name) ⇒ <code>String</code>
Checks if a save exists and returns an absolute path

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
**Returns**: <code>String</code> - - Path to string

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Save filename |

<a name="Omegga+writeSaveData"></a>

### omegga.writeSaveData(name, data)
unsafely load save data (wrap in try/catch)

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | save file name |
| data | <code>SaveData</code> | BRS JS Save data |

<a name="Omegga+readSaveData"></a>

### omegga.readSaveData(name) ⇒ <code>SaveData</code>
unsafely read save data (wrap in try/catch)

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
**Returns**: <code>SaveData</code> - - BRS JS Save Data

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | save file name |

<a name="Omegga+loadSaveData"></a>

### omegga.loadSaveData(data) ⇒ <code>Promise</code>
load bricks from save data and resolve when game finishes loading

**Kind**: instance method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| data | <code>SaveData</code> | BRS JS Save data |
|  | <code>Number</code> | save load X offset |
|  | <code>Number</code> | save load Y offset |
|  | <code>Number</code> | save load Z offset |
|  | <code>Boolean</code> | quiet mode |

<a name="Omegga+getSaveData"></a>

### omegga.getSaveData() ⇒ <code>Promise.&lt;SaveData&gt;</code>
get current bricks as save data

**Kind**: instance method of [<code>Omegga</code>](#Omegga)
**Returns**: <code>Promise.&lt;SaveData&gt;</code> - - BRS JS Save Data
<a name="Omegga.log"></a>

### Omegga.log(...args)
send a console log to the readline terminal or stdout

**Kind**: static method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| ...args | <code>args</code> | things to print out |

<a name="Omegga.error"></a>

### Omegga.error(...args)
send a console error to the readline terminal or stderr

**Kind**: static method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| ...args | <code>args</code> | things to print out |

<a name="Omegga.warn"></a>

### Omegga.warn(...args)
send a console warn to the readline terminal or stdout

**Kind**: static method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| ...args | <code>args</code> | things to print out |

<a name="Omegga.setTerminal"></a>

### Omegga.setTerminal(...term)
send a console log to the readline terminal or console

**Kind**: static method of [<code>Omegga</code>](#Omegga)

| Param | Type | Description |
| --- | --- | --- |
| ...term | <code>args</code> | things to print out |

<a name="Player"></a>

## Player
**Kind**: global class

* [Player](#Player)
    * [new Player(omegga, name, id, controller, state)](#new_Player_new)
    * _instance_
        * [.clone()](#Player+clone) ⇒ [<code>Player</code>](#Player)
        * [.raw()](#Player+raw) ⇒ <code>Array.&lt;String&gt;</code>
        * [.isHost()](#Player+isHost) ⇒ <code>Boolean</code>
        * [.clearBricks(quiet)](#Player+clearBricks)
        * [.getRoles()](#Player+getRoles) ⇒ <code>Array.&lt;String&gt;</code>
        * [.getPermissions()](#Player+getPermissions) ⇒ <code>Object</code>
        * [.getNameColor()](#Player+getNameColor) ⇒ <code>String</code>
        * [.getPosition()](#Player+getPosition) ⇒ <code>Promise.&lt;List.&lt;Number&gt;&gt;</code>
    * _static_
        * [.getRoles(omegga, id)](#Player.getRoles) ⇒ <code>Array.&lt;String&gt;</code>
        * [.getPermissions(omegga, id)](#Player.getPermissions) ⇒ <code>Object</code>

<a name="new_Player_new"></a>

### new Player(omegga, name, id, controller, state)
players are not to be constructed


| Param | Type | Description |
| --- | --- | --- |
| omegga | <code>Omegga</code> | Omegga Instance |
| name | <code>String</code> | Player Name |
| id | <code>String</code> | Player Id |
| controller | <code>String</code> | Player Controller |
| state | <code>String</code> | Player State |

<a name="Player+clone"></a>

### player.clone() ⇒ [<code>Player</code>](#Player)
Clone a player

**Kind**: instance method of [<code>Player</code>](#Player)
<a name="Player+raw"></a>

### player.raw() ⇒ <code>Array.&lt;String&gt;</code>
Get raw player info (to feed into a constructor)

**Kind**: instance method of [<code>Player</code>](#Player)
<a name="Player+isHost"></a>

### player.isHost() ⇒ <code>Boolean</code>
true if the player is the host

**Kind**: instance method of [<code>Player</code>](#Player)
<a name="Player+clearBricks"></a>

### player.clearBricks(quiet)
clear this player's bricks

**Kind**: instance method of [<code>Player</code>](#Player)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| quiet | <code>Boolean</code> | <code>false</code> | quiet mode |

<a name="Player+getRoles"></a>

### player.getRoles() ⇒ <code>Array.&lt;String&gt;</code>
get a player's roles, if any

**Kind**: instance method of [<code>Player</code>](#Player)
<a name="Player+getPermissions"></a>

### player.getPermissions() ⇒ <code>Object</code>
get a player's permissions in a map like `{"Bricks.ClearOwn": true, ...}`

**Kind**: instance method of [<code>Player</code>](#Player)
**Returns**: <code>Object</code> - - permissions map
<a name="Player+getNameColor"></a>

### player.getNameColor() ⇒ <code>String</code>
get player's name color

**Kind**: instance method of [<code>Player</code>](#Player)
**Returns**: <code>String</code> - - 6 character hex string
<a name="Player+getPosition"></a>

### player.getPosition() ⇒ <code>Promise.&lt;List.&lt;Number&gt;&gt;</code>
get player's position

**Kind**: instance method of [<code>Player</code>](#Player)
**Returns**: <code>Promise.&lt;List.&lt;Number&gt;&gt;</code> - - [x, y, z] coordinates
<a name="Player.getRoles"></a>

### Player.getRoles(omegga, id) ⇒ <code>Array.&lt;String&gt;</code>
get a player's roles, if any

**Kind**: static method of [<code>Player</code>](#Player)
**Returns**: <code>Array.&lt;String&gt;</code> - - list of roles

| Param | Type | Description |
| --- | --- | --- |
| omegga | <code>Omegga</code> | omegga instance |
| id | <code>String</code> | player uuid |

<a name="Player.getPermissions"></a>

### Player.getPermissions(omegga, id) ⇒ <code>Object</code>
get a player's permissions in a map like `{"Bricks.ClearOwn": true, ...}`

**Kind**: static method of [<code>Player</code>](#Player)
**Returns**: <code>Object</code> - - permissions map

| Param | Type | Description |
| --- | --- | --- |
| omegga | <code>Omegga</code> | Omegga instance |
| id | <code>String</code> | player uuid |
