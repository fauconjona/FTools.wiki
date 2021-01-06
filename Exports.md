
So here, we have exports can be called for any resource from client side.

## CreateMarkerEvent

Create a marker event

**Parameters:**
-   Identifier (string): need to be unique
-   Type (int): Marker type, you can find them  [here](https://runtime.fivem.net/doc/natives/#_0x28477EC23D892089)
-   Pos (Vector3): Position
-   Scale (Vector3): 3D scale
-   Color (object {R, G, B}): RGB color
-   MaxDistance (float): Max distance to see the marker

**Result:**

 - created (bool): Correctly Created

*Example:*
```lua
exports['FTools']:CreateMarkerEvent(
	"drink", 
	27, 
	{ X = 123.24, Y = -624.25, Z = 205.05 }, 
	{ X = 1.5, Y = 1.5, Z = 1.0 }, 
	{ R = 255, G = 0, B = 0 }, 
	50.0
)
```

## CreateMarkerEventExtended

Create a marker event with more options

**Parameters:**
- Identifier (string): need to be unique
- Type (int): Marker type, you can find them  [here](https://runtime.fivem.net/doc/natives/#_0x28477EC23D892089)
- Pos (Vector3): Position
- Scale (Vector3): 3D scale
- Color (object {R, G, B}): RGB color
- MaxDistance (float): Max distance to see the marker
- BobUpAndDown (bool): Make the marker go up and down
- FaceCamera (bool): Make the marker always facing the camera
- Rotate (bool): Make the marker rotate
- Accessibility(int): Set accessibility (0 = any, 1 = not in a vehicle, 2 = inside a vehicle)
- OnEnter(string / function) (optional): Action triggered when enter the marker
- OnExit(string / function) (optional): Action triggered when exit the marker

**Result:**

 - created (bool): Correctly Created

*Example:*
```lua
exports['FTools']:CreateMarkerEventExtended(
	"drink", 
	27, 
	{ X = 123.24, Y = -624.25, Z = 205.05 }, 
	{ X = 1.5, Y = 1.5, Z = 1.0 }, 
	{ R = 255, G = 0, B = 0 }, 
	50.0,
	false,
	false,
	true,
        false
)
```

## DeleteMarkerEvent

Delete a marker event

**Parameters:**
- Identifier (string): marker identifier

*Example:*
```lua
exports['FTools']:DeleteMarkerEvent("drink")
```

## AddTextToMarkerEvent

Add a 3D text to a marker

**Parameters:**
- Identifier (string): marker identifier
- Text (string): the text to display
- Font (int): Same as GTAV fonts
- Color (object {R, G, B}): RGB color
- Scale (Vector2): 2D scale
- Pos (Vector3): Position relative to the marker
- MaxDistance (float): Max distance to see the text

**Result:**

 - added (bool): Correctly Added

*Example:*
```lua
exports['FTools']:AddTextToMarkerEvent(
	"drink", 
	"Water", 
	0, 
	{ R = 255, G = 255, B = 255 }, 
	{ X = 0.8, Y = 0.8 }, 
    { X = 0.0, Y = 1.5, Z = 0.0 },
    5.0
)
```


## AddActionToMarkerEvent

Add an event action to a marker

**Parameters:**
- Identifier (string): marker identifier
- Action (int) : Trigger type (0: Auto / 1: Control Pressed)
- Control (int): Control index, list  [here](https://docs.fivem.net/game-references/controls/)
- HelpText (string): Help text display when can be triggered
- Callback (string / function): event or callback to trigger
- Params (dynamic): parameter to send to the event or callback

**Result:**

 - added (bool): Correctly Added

*Example:*
```lua
exports['FTools']:AddActionToMarkerEvent(
	"drink", 
	1, 
	38, 
	"Press ~INPUT_PICKUP~ to drink", 
	function(text)
        print(text)
    end, 
    "Drinking"
)
```

## CreateText3D

Create a 3D text

**Parameters:**
- Identifier (string): need to be unique
- Text (string): the text to display
- Font (int): Same as GTAV fonts
- Color (object {R, G, B}): RGB color
- Scale (Vector2): 2D scale
- Pos (Vector3): World position
- MaxDistance (float): Max distance to see the text

**Result:**

 - created (bool): Correctly Created

*Example:*
```lua
exports['FTools']:CreateText3DOnEntity(
	"drink_text", 
	"Water", 
	0, 
	{ R = 255, G = 255, B = 255 }, 
	{ X = 0.8, Y = 0.8 }, 
    { X = 123.24, Y = -624.25, Z = 206.55 },
    5.0
)
```

## CreateText3DOnEntity

Create a 3D text fixed to an entity

**Parameters:**
- Identifier (string): need to be unique
- Text (string): the text to display
- Font (int): Same as GTAV fonts
- Color (object {R, G, B}): RGB color
- Scale (Vector2): 2D scale
- Pos (Vector3): Relative position
- MaxDistance (float): Max distance to see the text
- Entity (int): Handle of the entity

**Result:**

 - created (bool): Correctly Created

*Example:*
```lua
exports['FTools']:CreateText3D(
	"player_name", 
	"My Name", 
	0, 
	{ R = 255, G = 255, B = 255 }, 
	{ X = 0.8, Y = 0.8 }, 
    { X = 0.0, Y = 0.0, Z = 1.2 },
    5.0,
    GetPlayerId()
)
```

## DeleteText3D

Delete a 3D text

**Parameters:**
- Identifier (string): Text identifier

*Example:*
```lua
exports['FTools']:DeleteText3D("drink_text")
```

## CreateArea

Create an area

**Parameters:**
- Identifier (string): need to be unique
- Type (int): Marker type (Sphere, Circle, Box, Custom)
- Data (object): Shape data
- OnEnter (string / function): On enter event or callback
- OnExit (string / function): On exit event or callback
- Params (dynamic): parameter to send to the event or callback
- Debug (bool): Display the area to debug

**Result:**

 - created (bool): Correctly Created

*Example:*
```lua
exports['FTools']:CreateArea(
	"sphere", 
	0, 
	{
        Pos = { X = 88.97, Y = -619.91, Z = 44.31 },
        Radius = 10.0
    }, 
    function(text)
        print("Enter: " .. text)
    end, 
    function(text)
        print("Exit: " .. text)
    end, 
    "Sphere Area", 
    true
)
```

## IsEntityInArea

Check if an entity is in the area

**Parameters:**
- Identifier (string): identifier of the area
- handle (int): Handle of the entity

**Result:**

 - inside (bool): Enity is inside

*Example:*
```lua
local inside = exports['FTools']:IsEntityInArea(
	"sphere", 
	PlayerPedId()
)
```

## IsCoordsInArea

Check if coords are in the area

**Parameters:**
- Identifier (string): identifier of the area
- x (float)
- y (float)
- z (float)

**Result:**

 - inside (bool): Coords inside

*Example:*
```lua
local inside = exports['FTools']:IsCoordsInArea(
	"sphere", 
	100.0,
	1971.0,
	26.48
)
```

## GetFirstAreaEntityIsIn

Get first area where the entity is in

**Parameters:**
- handle (int): Handle of the entity

**Result:**

 - area (string): first area

*Example:*
```lua
local currentArea = exports['FTools']:GetFirstAreaEntityIsIn(
	PlayerPedId()
)
```

## GetFirstAreaCoordsIsIn

Get first area where the coords are in

**Parameters:**
- x (float)
- y (float)
- z (float)

**Result:**

 - area (string): first area

*Example:*
```lua
local currentArea = exports['FTools']:GetFirstAreaCoordsIsIn(
	100.0,
	1971.0,
	26.48
)
```

## GetAreasEntityIsIn

Get all areas where the entity is in

**Parameters:**
- handle (int): Handle of the entity

**Result:**

 - areas (string[]): all areas

*Example:*
```lua
local areas = exports['FTools']:GetAreasEntityIsIn(
	PlayerPedId()
)
```

## GetAreasCoordsIsIn

Get all areas where the coords are in

**Parameters:**
- x (float)
- y (float)
- z (float)

**Result:**

 - areas (string[]): all areas

*Example:*
```lua
local currentArea = exports['FTools']:GetAreasCoordsIsIn(
	100.0,
	1971.0,
	26.48
)
```

## DeleteArea

Delete an area

**Parameters:**
- Identifier (string): Area identifier

*Example:*
```lua
exports['FTools']:DeleteArea("sphere")
```

## CreatePickup

Create a pickup

**Parameters:**
- Pos (Vector3): Position
- Model (string): prop model
- Dynamic (bool): is dynamic
- OnGround (bool): Spawn on ground when spawn
- DeleteOnAction (bool): delete when triggered
- Action (int) : Trigger type (0: Auto / 1: Control Pressed)
- Control (int): Control index, list  [here](https://docs.fivem.net/game-references/controls/)
- HelpText (string): Help text display when can be triggered
- Callback (string / function): event or callback to trigger
- Params (dynamic): parameter to send to the event or callback

**Result:**

 - NetHandle (int): Net Handle of the pickup prop, if any error you get `-1`

*Example:*
```lua
local pos = GetEntityCoords(PlayerPedId(), false)
exports['FTools']:CreatePickup(
    { X = pos.x, Y = pos.y, Z = pos.z },
    "prop_anim_cash_pile_01",
    true,
    true,
    true,
    1,
    38,
    "Press ~INPUT_PICKUP~ to get cash",
    "GetCash",
    "50$"
)
```

## DeletePickup

Delete a pickup

**Parameters:**
- NetHandle (int): Net Handle of the pickup prop

*Example:*
```lua
exports['FTools']:DeletePickup(netId)
```

## ShowNotification

Show a notification

**Parameters:**
- Text (string): Notification text

*Example:*
```lua
exports['FTools']:ShowNotification("Hello World")
```