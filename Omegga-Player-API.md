<a name="Player"></a>

## Player
**Kind**: global class

* [Player](#Player)
    * [new Player(omegga, name, id, controller, state)](#new_Player_new)
    * _instance_
        * [.getOmegga()](#Player+getOmegga) ⇒ <code>Omegga</code>
        * [.clone()](#Player+clone) ⇒ [<code>Player</code>](#Player)
        * [.raw()](#Player+raw) ⇒ <code>Array.&lt;String&gt;</code>
        * [.isHost()](#Player+isHost) ⇒ <code>Boolean</code>
        * [.clearBricks(quiet)](#Player+clearBricks)
        * [.getRoles()](#Player+getRoles) ⇒ <code>Array.&lt;String&gt;</code>
        * [.getPermissions()](#Player+getPermissions) ⇒ <code>Object</code>
        * [.getNameColor()](#Player+getNameColor) ⇒ <code>String</code>
        * [.getPosition()](#Player+getPosition) ⇒ <code>Promise.&lt;List.&lt;Number&gt;&gt;</code>
        * [.getGhostBrick()](#Player+getGhostBrick) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getPaint()](#Player+getPaint) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getTemplateBounds()](#Player+getTemplateBounds) ⇒ <code>Promise.&lt;Object&gt;</code>
        * [.getTemplateBoundsData()](#Player+getTemplateBoundsData) ⇒ <code>Promise.&lt;SaveData&gt;</code>
        * [.loadDataAtGhostBrick(saveData)](#Player+loadDataAtGhostBrick) ⇒ <code>Promise</code>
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

<a name="Player+getOmegga"></a>

### player.getOmegga() ⇒ <code>Omegga</code>
Returns omegga

**Kind**: instance method of [<code>Player</code>](#Player)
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
<a name="Player+getGhostBrick"></a>

### player.getGhostBrick() ⇒ <code>Promise.&lt;Object&gt;</code>
gets a user's ghost brick info (by uuid, name, controller, or player object)

**Kind**: instance method of [<code>Player</code>](#Player)
**Returns**: <code>Promise.&lt;Object&gt;</code> - - ghost brick data
<a name="Player+getPaint"></a>

### player.getPaint() ⇒ <code>Promise.&lt;Object&gt;</code>
gets a user's paint tool properties

**Kind**: instance method of [<code>Player</code>](#Player)
**Returns**: <code>Promise.&lt;Object&gt;</code> - - paint data
<a name="Player+getTemplateBounds"></a>

### player.getTemplateBounds() ⇒ <code>Promise.&lt;Object&gt;</code>
gets the bounds of the template in the user's clipboard (bounds of original selection box)

**Kind**: instance method of [<code>Player</code>](#Player)
**Returns**: <code>Promise.&lt;Object&gt;</code> - - template bounds
<a name="Player+getTemplateBoundsData"></a>

### player.getTemplateBoundsData() ⇒ <code>Promise.&lt;SaveData&gt;</code>
get bricks inside template bounds

**Kind**: instance method of [<code>Player</code>](#Player)
**Returns**: <code>Promise.&lt;SaveData&gt;</code> - - BRS JS Save Data
<a name="Player+loadDataAtGhostBrick"></a>

### player.loadDataAtGhostBrick(saveData) ⇒ <code>Promise</code>
load bricks at ghost brick location

**Kind**: instance method of [<code>Player</code>](#Player)
**Returns**: <code>Promise</code> - - BRS JS Save Data

| Param | Type | Description |
| --- | --- | --- |
| saveData | <code>SaveData</code> | player or player identifier |
|  | <code>Number</code> | save load X offset |
|  | <code>Number</code> | save load Y offset |
|  | <code>Number</code> | save load Z offset |
|  | <code>Boolean</code> | quiet mode |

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