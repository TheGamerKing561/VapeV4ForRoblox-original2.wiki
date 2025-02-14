# Getting Started
Hello! This is the page where the documentation is held.<br>For starters, please choose which type of script you would like to use.

- [CustomModule (Internal, used to make a module that loads during vape runtime)](#CustomModule)
- [Independent (External, using it like a normal ui library)](#Independent)

# CustomModule

Vape stores game related modules in the folder vape/games<br>All of them are associated using the game's unique PlaceId.

```
6872274481.lua - Bedwars Main Game
```

You can grab a game's PlaceId by running the related code in said choice of executor.

```lua
setclipboard(tostring(game.PlaceId))
```

## Child Places

Child places with the same game code can be loaded like this to ensure the same settings will be loaded no matter the type.<br>(this is an example for 8444591321 - Bedwars Micro Game)

```lua
local vape = shared.vape
vape.Place = 6872274481 -- setting the profile location to Bedwars Main Game
loadfile('newvape/games/6872274481.lua')() -- loading the Bedwars Main Game module
```

## Vape Library

Next is the vape table where all API's & objects are stored<br>This can be used for all subsections of the documentation.

```lua
local vape = shared.vape
```

## Example

```lua
local vape = shared.vape

local test = vape.Categories.Combat:CreateModule({
    Name = 'Test',
    Function = function(callback)
        print(callback, 'module enabled!')
    end,
    Tooltip = 'This is a test module'
})
```

# Independent

Loading the vape library is as simple as setting a local variable to the loadstring<br>This is where all API's & objects are stored.

```lua
shared.VapeIndependent = true
local vape = loadstring(game:HttpGet('https://raw.githubusercontent.com/7GrandDadPGN/VapeV4ForRoblox/main/NewMainScript.lua', true))()
```

## Saving

From there you can now set a config name by setting vape.Place
> [!NOTE]
> Make sure its a valid Windows file name!

```
vape.Place = 'customplace'
```

## Loading

Next is creating the actual script using the components found in the documentation<br>Once you are done you can call init at the end of the script to load all settings relating to the specified file.
```
vape:Init()
```

## Example

```lua
shared.VapeIndependent = true
local vape = loadstring(game:HttpGet('https://raw.githubusercontent.com/7GrandDadPGN/VapeV4ForRoblox/main/NewMainScript.lua', true))()
vape.Place = 'Universal'

local test = vape.Categories.Combat:CreateModule({
    Name = 'Test',
    Function = function(callback)
        print(callback, 'module enabled!')
    end,
    Tooltip = 'This is a test module'
})

vape:Init()
```

# Resources

- [Module](Module)
- [Category](Category)
- [Libraries](Libraries)
- [Components](Components)