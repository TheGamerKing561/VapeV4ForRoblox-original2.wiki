![Category](img/category.png "Category")

### Example
```lua
local category = vape:CreateCategory({
	Name = 'Combat',
	Icon = getcustomasset('newvape/assets/combaticon.png'),
	Size = UDim2.fromOffset(13, 14)
})
```

### Parameters

| Name | Type | Required | Description |
| ---- | --- | --- | --- |
| Name | string | Yes | The name used for the category, indexing it with `vape.Categories.CategoryName` |
| Icon | string | Yes | A rbxasset path used for the icon of the category |
| Size | UDim2 | Yes | The size of the icon used in the categroy |

### Methods
| Name | Returns | Description | Example |
| --- | --- | --- | --- |
| Expand | None | Toggles the collapsed state of the category | ```category:Expand()``` |

### Properties
| Name | Type | Description |
| --- | --- | --- |
| Expanded | boolean | The current expanded state <br> `category.Expanded` |
| Children | Instance | A frame where you can parent gui objects inside |
| Object | Instance | Returns the category tab object that displays onscreen <br> `component.Object` |