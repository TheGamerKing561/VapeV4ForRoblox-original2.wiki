## Base
Indexing libraries can be done through the vape table
```lua
local library = vape.Libraries.LibraryName
```

## Vape
The main gui library

### Example
```lua
vape:Clean(game.Players.LocalPlayer.OnTeleport:Connect(function()
    print('cleaned up after vape uninjects')
end))
vape:Remove('SilentAim')
vape:TextGUIUpdate()
```

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| Remove | None | Removes a specified object name (module -> legit module -> category -> overlay) | ```vape:Remove('SilentAim')``` |
| UpdateTextGUI | None | Triggers an update to the TextGUI overlay | ```vape:UpdateTextGUI()``` |
| UpdateGUI | None | Triggers an update to the GUI Colors with the specified hsv parameters | ```vape:UpdateGUI(0.44, 1, 1)``` |
| Uninject | None | Turns off all modules and destroys the vape gui | ```vape:Uninject()``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Categories | table | A index value pair containing all vape categories <br> `vape.Categories.Combat` |
| Keybind | KeyCode | The current keybind used to toggle the vape menu <br> `vape.Keybind` |
| Loaded | boolean | A value dictating if the config has been loaded yet <br> `vape.Loaded` |
| Libraries | table | A index value pair containing all vape libraries <br> `vape.Libraries.targetinfo` |
| Modules | table | A index value pair containing all vape modules <br> `vape.Modules.SilentAim` |
| Place | string | The prefix appended onto the config name <br> `vape.Place` |
| RainbowTable | table | Looped table containing all color sliders with rainbow toggled <br> `vape.RainbowTable` |
| ThreadFix | boolean | A boolean relating to if the exploit supports fixing thread permissions <br> `vape.ThreadFix` |
| Version | string | The current gui version of vape <br> `vape.Version` |
| Windows | table | A value pair with all related windows inside (autohotbar, legit menu) <br> `vape.Windows` |

## Target Info
A library used for displaying the current target to the user

### Example
```lua
local targetinfo = vape.Libraries.TargetInfo
targetinfo.Targets[entity] = tick() + 1
```

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Targets | table | A index value pair containing all vaild targets from the entity library <br> `targetinfo.Targets` |

## Session Info
A library used for displaying information to the user

### Example
```lua
local sessioninfo = vape.Libraries.SessionInfo
local kills = sessioninfo:AddItem('Kills', 0, function(val) return val end, true)
kills:Increment()
```

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| AddItem | Item | Add's a item to the session info list <br> (name, default value, display function, saving) | ```sessioninfo:AddItem('Kills', 0, function(val) return val end, true)``` |
| Item -> Increment | None | Increments the value either by the specified parameter or 1 | ```kills:Increment(5)``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Objects | table | Contained lines used in the session info <br> `sessioninfo.Objects` |

## UI Pallet
A library containing all rendering standards for drawing the interface

### Example
```lua
local uipallet = vape.Libraries.uipallet
print(uipallet.Main, uipallet.Text, uipallet.Font)
```

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Main | Color3 | The main ui color used for all objects |
| Text | Color3 | The main ui text color used for all objects |
| Font | FontFace | The main font used for all objects |

## Color
A library for value shifting specific colors based on the ui pallet <br>(used for the darker parameter in components)

### Example
```lua
local color = vape.Libraries.color
print(color.Dark(Color3.new(1, 1, 1), 0.2), color.Light(Color3.new(), 0.2))
```

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| Dark | Color3 | Decreases the value of the Color3 based on the uipallet | ```color.Dark(Color3.new(1, 1, 1), 0.2)``` |
| Light | Color3 | Decreases the value of the Color3 based on the uipallet | ```color.Light(Color3.new(), 0.2)``` |

## Tween
A custom tweening library to handle objects not in workspace & two tweens at the same time

### Example
```lua
local tween = vape.Libraries.tween
local part = Instance.new('Part')
tween:Tween(part, TweenInfo.new(0.2), {Size = Vector3.new(3, 3, 3)})
tween:Tween(part, TweenInfo.new(0.2), {Position = Vector3.new(3, 3, 3)}, tween.tweentwo)
tween:Cancel(part)
tween:Cancel(part, tween.tweentwo)
```

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| Cancel | None | Cancel's a created tween <br> (second parameter is a table containing the tween) | ```tween:Cancel(part)``` |
| Tween | None | Create & Play's a roblox tween <br> (fifth parameter is a table containing the tween) | ```tween:Tween(part, TweenInfo.new(0.2), {Size = Vector3.new(3, 3, 3)})``` |

## Entity Library
Library dedicated to handling player characters & improving performance on loops.

### Example
```lua
local ent = entitylib.EntityMouse({
    Part = 'RootPart',
    Range = 100,
    Players = true,
    NPCs = false,
    Wallcheck = false,
    Sort = function(a, b) return a.Magnitude < b.Magnitude end
})
print(ent, 'entity near mouse')

for _, ent in entitylib.List do
    if ent.Targetable then
        print(ent.Player, 'targetable entity player in list', ent.  Targetable, ent.Character, ent.RootPart, ent.Head, ent.HipHeight)
    end
end

if entitylib.isAlive then
    print(entitylib.character.RootPart, 'local root from entity')
end
```

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| addEntity | None | Adding a custom entity to the entity table | ```entitylib.addEntity(workspace.NPC, nil)``` |
| removeEntity | None | Removing a entity targeted based on player / character (this is handled automatically) | ```entitylib.removeEntity(workspace.NPC)``` |
| refreshEntity | None | adds and removes a entity to refresh properties | ```entitylib.refreshEntity(workspace.NPC)``` |
| addPlayer | None | Adding a player entity | ```entitylib.addPlayer(plr)``` |
| removePlayer | None | Removing a player entity | ```entitylib.removePlayer(plr)``` |
| targetCheck | boolean | Checking if the entity is on a seperate team | ```entitylib.targetCheck(ent)``` |
| isVulnerable | boolean | Checking if the entity has no forcefield and is not dead | ```entitylib.isVulnerable(ent)``` |
| getEntity | Entity | Entity based off the specified parameter (entity character / player) | ```entitylib.getEntity(plr)``` |
| getEntityColor | Color3 | Color3 based on the TeamColor | ```text.TextColor3 = entitylib.getEntityColor(ent)``` |
| getUpdateConnections | table | table containing connections used to fire EntityUpdated | |
| Wallcheck | RaycastResult | RaycastResult dictating if an object is in the way of any targetable entities |
| EntityMouse | Entity | Entity from the table based on distance to the cursor | ```entitylib.EntityMouse({Part = 'RootPart', Range = 100, Players = true})``` |
| EntityPosition | Entity | Entity from the table based on distance to the localplayer | ```entitylib.EntityMouse({Part = 'RootPart', Range = 100, Players = true})``` |
| AllPosition | table | Table containing entities based on distance to the localplayer | ```entitylib.EntityMouse({Part = 'RootPart', Range = 100, Players = true})``` |
| start | None | Restarts the entity library | ```entitylib.start()``` |
| stop | None | Stops the entity library | ```entitylib.stop()``` |
| kill | None | Cleans up entity library | ```entitylib.kill()``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| isAlive | boolean | Boolean dictating if the local entity is alive |
| Running | boolean | Boolean for checking if the entity library is currently running |
| character | Entity | The local entity object |
| List | table | A table containing all entities excluding local entity |
| Connections | table | All connections handled by the entity library (playeradded / removing) |
| PlayerConnections | table | Connections for each player (team changed, character added / removing) |
| EntityThreads | table | Threads on entities waiting to be added (waitforchild) |
| Events | table | Events that are called based on certain actions (LocalAdded, LocalRemoved, EntityAdded, EntityUpdated, EntityRemoved) |

### Entity Properties
| Name | Type | Description |
| --- | --- | --- |
| Connections | table | Connections for if the entity health is changed (grabbed using entitylib.getUpdateConnections) |
| Character | Instance | The current character model |
| Health | number | The current entity health |
| Head | Instance | The current entity head part |
| Humanoid | Instance | THe current entity humanoid |
| HumanoidRootPart | Instance | The current entity root part |
| HipHeight | number | A number starting from root part deducing the entities height |
| MaxHealth | number | The current entity max health |
| NPC | boolean | Checking if the entity is a non player |
| Player | Instance | Entities player object if it does exist |
| RootPart | Instance | Alias for HumanoidRootPart |
| TeamCheck | function | A function used for checking the entities team if specified |

## getfontsize
Custom function to get the size of FontFace, replacement for textService:GetTextSize

### Example
```lua
local getfontsize = vape.Libraries.getfontsize
print(getfontsize('Hello world!', 16, Font.fromEnum(Enum.Font.Arial)))
```