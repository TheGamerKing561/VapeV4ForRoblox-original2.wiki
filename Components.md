## Base

### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| Name | string | Yes | The name used for the component <br> `Name = 'test'` |
| Function | function | No | A function that is called when the component is changed <br> `Function = function(val) print(val, 'changed') end` |
| Tooltip | string | No | A tooltip explaining what the component does <br> ![Tooltip](img/tooltip.png "Tooltip") <br> `Tooltip = 'Hi! This is a tooltip.'` |
| Default | boolean / number / string | No | Most components will reference Default for the starting value <br> `Default = true or 10 or 'value'` |
| Visible | boolean | No | Setting the render object's .Visible property on creation <br> `Visible = true or false` |
| Darker | boolean | No | Darkens the render object's BackgroundColor <br> `Darker = true or false` |

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| Save | table | Returns a table to be encoded into the config file | ```toggle:Save()``` |
| Load | None | Passes a table decoded from the config file | ```toggle:Load(options)``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Object | Instance | Returns the render object that displays onscreen <br> `component.Object` |

## Toggle
![Toggle](img/toggle.png "Toggle")

### Example
```lua
local toggle
toggle = test:CreateToggle({
    Name = 'Custom Properties',
    Function = function(callback)
        print(callback, 'toggle enabled!')
    end,
    Tooltip = 'This is a test toggle.'
})
```

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| Toggle | None | Sets the state to the opposite of the current state | ```toggle:Toggle()``` |

### Properties
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| Enabled | boolean | No | The current toggle state <br> `toggle.Enabled` |

## Slider
![Slider](img/slider.png "Slider")

### Example
```lua
local slider
slider = test:CreateSlider({
    Name = 'Speed',
    Min = 1,
    Max = 150,
    Function = function(val)
        print(val, 'slider value changed')
    end,
    Suffix = function(val)
        return val == 1 and 'stud' or 'studs'
    end,
    Tooltip = 'This is a test slider.'
})
```

### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| Min | number | Yes | The minimum value the state can be set to <br> (it can be bypassed by directly setting the value) <br> `Min = 1` |
| Max | number | Yes | The maximum value the state can be set to <br> (it can be bypassed by directly setting the value) <br> `Max = 150` |
| Suffix | string / function | No | Adds a string onto the end of the specified value, uses either a return value or string |
| Decimal | number | No | Floors the slider state to the number provided <br> (10 floors to the first decimal place, 100 second, etc) <br> `Decimal = 10` |

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| SetValue | None | Sets the state to the provided parameter | ```slider:SetValue(50)``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Value | number | The current slider state <br> `slider.Value` |

## RangeSlider
![RangeSlider](img/rangeslider.png "RangeSlider")

### Example
```lua
local rangeslider
rangeslider = test:CreateRangeSlider({
    Name = 'CPS',
    Min = 1,
    Max = 20,
    DefaultMin = 8,
    DefaultMax = 12,
    Function = function(val)
        print(val, 'range slider value changed')
        print(rangeslider:GetRandomValue(), 'random value!')
    end,
    Tooltip = 'This is a test slider.'
})
```

### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| Min | number | Yes | The minimum value the range can be set to <br> (it can be bypassed by directly setting the value) <br> `Min = 1` |
| Max | number | Yes | The maximum value the range can be set to <br> (it can be bypassed by directly setting the value) <br> `Max = 20` |
| DefaultMin | number | No | The default state of the start <br> `DefaultMin = 8` |
| DefaultMax | number | No | The default state of the end <br> `DefaultMax = 12` |

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| SetValue | None | Sets the state to the provided parameters <br> (second parameter is left or right) | ```slider:SetValue(8, false); slider:SetValue(12, true)``` |
| GetRandomValue | number | Gets a value between the specified range | ```slider:GetRandomValue()``` |

## ColorSlider
![ColorSlider](img/colorslider.png "ColorSlider")

### Example
```lua
local colorslider
colorslider = test:CreateColorSlider({
    Name = 'Player Color',
    Function = function(hue, sat, val, opacity)
        print(hue, sat, val, opacity, 'color slider value changed')
    end,
    Tooltip = 'This is a test color slider.'
})
```

### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| DefaultHue | number | No | The default hue <br> `DefaultHue = 0.6` |
| DefaultSat | number | No | The default saturation <br> `DefaultSat = 1` |
| DefaultValue | number | No | The default value <br> `DefaultValue = 1` |
| DefaultOpacity | number | No | The default opacity <br> `DefaultOpacity = 1` |

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| SetValue | None | Sets the state to the provided parameters <br> (hue, sat, val, opacity) | ```colorslider:SetValue(0.44, 1, 1, 1)``` |
| Toggle | None | Toggles the rainbow state | ```colorslider:Toggle()``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Hue | number | The current hue state <br> `slider.Hue` |
| Sat | number | The current saturation state <br> `slider.Sat` |
| Value | number | The current value state <br> `slider.Value` |
| Opacity | number | The current opacity state <br> `slider.Opacity` |
| Rainbow | boolean | The current rainbow state <br> `slider.Rainbow` |

## Dropdown
![Dropdown](img/dropdown.png "Dropdown")

### Example
```lua
local dropdown
dropdown = test:CreateDropdown({
    Name = 'Move Mode',
    List = {'MoveDirection', 'Direct'},
    Function = function(val)
        print(val, 'dropdown value changed')
    end,
    Tooltip = 'This is a test dropdown.'
})
```

### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| List | table | Yes | The default hue <br> `List = {'apple', 'orange', 'banana'}` |

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| SetValue | None | Sets the state to the provided parameter | ```dropdown:SetValue('apple')``` |
| Change | None | Changes the list used by the dropdown <br> (if the current value does not exist in the new list, it will be set to the first entry) | ```dropdown:Change({'grapes', 'watermeleon', 'mango'})``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Value | number | The current dropdown state <br> `dropdown.Value` |

## TextBox
![TextBox](img/textbox.png "TextBox")

### Example
```lua
local textbox
textbox = test:CreateTextBox({
    Name = 'Animation',
    Function = function(enter)
        print(textbox.Value, enter, 'textbox value set')
    end,
    Placeholder = 'anim (num only)',
    Tooltip = 'This is a test textbox.'
})
```

### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| Placeholder | string | No | The placeholder used for the textbox <br> `Placeholder = 'placeholder'` |

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| SetValue | None | Sets the state to the provided parameter | ```textbox:SetValue('apple')``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Value | string | The current textbox state <br> `textbox.Value` |

## TextList
![TextList](img/textlist.png "TextList")

### Example
```lua
local textlist
textlist = test:CreateTextList({
    Name = 'Parts',
    Function = function()
        for _, v in textlist.List do
            print(table.find(SearchList.ListEnabled, v) and true or false, 'entry state')
        end
    end,
    Placeholder = 'part name',
    Tooltip = 'This is a test textlist.'
})
```

### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| Placeholder | string | No | The placeholder used for the addbox <br> `Placeholder = 'placeholder'` |

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| ChangeValue | None | Add and remove entries | ```textlist:ChangeValue('Head')``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| List | table | The current list state <br> `textlist.List` |
| ListEnabled | table | The current enabled list state <br> `textlist.ListEnabled` |

## Targets
![Targets](img/targets.png "Targets")

### Example
```lua
local targets
targets = test:CreateTargets({
    Players = true,
    Function = function()
        print('target check changed', targets.Players.Enabled)
    end,
    Tooltip = 'This is a test target list.'
})
```

### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| Players | boolean | No | The default value for player check <br> `Players = true` |
| NPCs | boolean | No | The default value for npc check <br> `NPCs = false` |
| Invisible | boolean | No | The default value for the invisible check <br> `Invisible = false` |
| Walls | boolean | No | The default value for the wall check <br> `Walls = false` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Players | Toggle | The current player check state <br> `targets.Players.Enabled` |
| NPCs | Toggle | The current npc check state <br> `targets.NPCs.Enabled` |
| Invisible | Toggle | The current invisible check state <br> `targets.Invisible.Enabled` |
| Walls | Toggle | The current wall check state <br> `targets.Walls.Enabled` |

## Button
![Button](img/button.png "Button")

### Example
```lua
test:CreateButton({
    Name = 'Blend Fruit',
    Function = function() print('clicked') end
})
```

## Font
![Font](img/font.png "Font")

### Example
```lua
local font
font = test:CreateFont({
    Name = 'Font',
    Blacklist = 'Arial',
    Function = function(val)
        print(val, 'fontface value changed')
        --text.FontFace = val
    end,
    Tooltip = 'This is a test font changer.'
})
```

### Parameters
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| Blacklist | string | No | The default font to put at the top of the list |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Value | Font | The current font state <br> `font.Value` |