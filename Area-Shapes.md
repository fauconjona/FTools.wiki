Here, you'll find all area shape available.

But first, let's talk about area events, `OnEnter` and `OnExit` actions are optional, but there are FTools events client and server side:

## OnEnterArea 

Triggered when a player enters the area

**Parameters:**
- Identifier (string): Area identifier
- Pos (Vector3): Player position when triggered

*Example:*
```lua
RegisterServerEvent("FTools:OnEnterArea")
AddEventHandler("FTools:OnEnterArea", function(id, pos)
    print(source .. " enters in " .. id .. " / X: " .. pos.X .. ", Y: " .. pos.Y .. ", Z: " .. pos.Z)
end)
```

## OnExitArea 

Triggered when a player exits the area

**Parameters:**
- Identifier (string): Area identifier
- Pos (Vector3): Player position when triggered

*Example:*
```lua
RegisterServerEvent("FTools:OnExitArea")
AddEventHandler("FTools:OnExitArea", function(id, pos)
    print(source .. " exit of " .. id .. " / X: " .. pos.X .. ", Y: " .. pos.Y .. ", Z: " .. pos.Z)
end)
```

# Shapes

When you create an area, you need to specify data shape. As you can see here:
```lua
createArea 'box' {
    Type = 2,
    Data = {
        Pos1 = { X = 88.97, Y = -619.91, Z = 44.31 },
        Pos2 = { X = 92.97, Y = -613.91, Z = 47.31 },
        Angle = 90.0
    }
}
```
## Sphere

**Type:** 0

**Parameters:**
- Pos (Vector3): Center of the sphere
- Radius (int): Radius of the sphere

*Example:*
```lua
addArea 'sphere' {
    Type = 0,
    Data = {
        Pos = { X = 88.97, Y = -619.91, Z = 44.31 },
        Radius = 10.0
    }
}
```

## Circle

**Type:** 1

**Parameters:**
- Pos (Vector2): Center of the circle
- Radius (int): Radius of the circle

*Example:*
```lua
addArea 'circle' {
    Type = 1,
    Data = {
        Pos = { X = 88.97, Y = -619.91 },
        Radius = 10.0
    }
}
```

## Box

**Type:** 2

**Parameters:**
- Pos1 (Vector3): Position of the first point
- Pos2 (Vector3): Position of the second point
- Angle (float): Angle in degrees

*Example:*
```lua
addArea 'box' {
    Type = 2,
    Data = {
        Pos1 = { X = 88.97, Y = -619.91, Z = 44.31 },
        Pos2 = { X = 92.97, Y = -613.91, Z = 47.31 },
        Angle = 90.0
    }
}
```

## Rectangle

**Type:** 3

**Parameters:**
- Pos1 (Vector2): Position of the first point
- Pos2 (Vector2): Position of the second point
- Angle (float): Angle in degrees

*Example:*
```lua
addArea 'rectangle' {
    Type = 3,
    Data = {
        Pos1 = { X = 88.97, Y = -639.91 },
        Pos2 = { X = 92.97, Y = -633.91 },
        Angle = 90.0
    }
}
```

## Custom

**Type:** 4

**Parameters:**
- Points (Vector2[]): Array of all points

*Example:*
```lua
addArea 'custom' {
    Type = 4,
    Data = {
        Points = {
            { X = 98.98, Y = -589.53 },
            { X = 119.22, Y = -588.15 },
            { X = 145.52, Y = -574.65 },
            { X = 152.26, Y = -560.17 },
            { X = 139.72, Y = -559.68 },
            { X = 129.22, Y = -557.61 },
            { X = 96.06, Y = -545.34 },
            { X = 82.1, Y = -582.92 }
        }
    }
}
```