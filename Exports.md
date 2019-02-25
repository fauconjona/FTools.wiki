# Exports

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

*Example:*
```lua
exports['FTools']:CreateMarkerEventExtended(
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
- rotate (bool): Make the marker rotate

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
	true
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

*Example:*
```lua
exports['FTools']:CreateText3D(
	"drink_text", 
	"Water", 
	0, 
	{ R = 255, G = 255, B = 255 }, 
	{ X = 0.8, Y = 0.8 }, 
    { X = 123.24, Y = -624.25, Z = 206.55 },
    5.0
)
```