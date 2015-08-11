## .DisplayItemTooltip
### Syntax
obj.DisplayItemTooltip()
### Returns
<dl>
<dt>Tooltip
<dd>''Special''
<dd>Shows the item's Tooltip
</dl>

## .GetAuthorInfo
### Syntax
obj.GetAuthorInfo()
### Returns
<dl>
<dt>authorID
<dd>''String''
<dd>A GUID unique to the creator of the item.
</dl>

## .GetCooldown
### Syntax
obj.GetCooldown()
### Returns
<dl>
<dt>cooldown
<dd>''Number''
<dd>Returns the cooldown of the item in seconds.
</dl>

## .GetFlavorText
### Syntax
obj.GetFlavorText()
### Returns
<dl>
<dt>white 1
<dd>''String''
<dd>White Text Line 1 of item.
<dt>white 2
<dd>''String''
<dd>White Text Line 2 of item.
<dt>comment
<dd>''String''
<dd>Yellow Text of item.
<dt>useText
<dd>''String''
<dd>Green On Use Text of item.
</dl>
### Example
> `local white1, white2, comment, use = obj.GetFlavorText()`

## .GetGUID
### Syntax
obj.GetGUID()
### Returns
<dl>
<dt>itemGuid
<dd>''String''
<dd>GUID of the current item.
</dl>

## .GetItemComplexity
### Syntax
obj.GetItemComplexity()
### Returns
<dl>
<dt>complexity
<dd>''String''
<dd>Retruns "standard" or "advanced" depending on if it is a standard or advanced item.
</dl>

## .GetItemInfo
### Syntax
obj.GetItemInfo()
### Returns
<dl>
<dt>name
<dd>''String''
<dd>The item's name.
<dt>icon
<dd>''String''
<dd>The item's icon path.
<dt>quality
<dd>''Number''
<dd>Number form 0 to 6 representing item quality. 0 being Grey, 6 being Heirloom.
<dt>stackSize
<dd>''Number''
<dd>The stack size of the item
<dt>itemType
<dd>''Number''
<dd>A number indicating if this is a custom item or an official GHI item from a special source. This return can usually be left out.
</dl>
###  Example
> `
local name, icon, quality, stackSize, itemType = obj.GetItemInfo()
>`

## .GetLastCastTime
### Syntax
obj.GetLastCastTime()
### Returns
<dl>
<dt>lastCast
<dd>''Number''
<dd>Numerical value of the time the item was used last.
</dl>

## .GetSimpleAction
### Syntax
obj.GetSimpleAction(index)
###  Arguments
<dl>
<dt>index
<dd>''Number''
<dd>The index in the list of actions you wish ti get.
</dl>
### Returns
<dl>
<dt>action
<dd>''Table''
<dd>Returns a table containing the details of the action.
</dl>
### Example
> `
local action = itemAPI.GetSimpleAction(1)
for i,v in pairs(action) do
print(i, v)
end
>`

## .GetSimpleActionCount
### Syntax
obj.GetSimpleActionCount()
### Returns
<dl>
<dt>actionCount
<dd>''Number''
<dd>The number of simple actions an item has.
</dl>

## .GetVersions
### Syntax
obj.GetVersions()
### Returns
<dl>
<dt>versions
<dd>''Number''
<dd>This is the number of versions of the item save. The version increases for every edit.
</dl>


## .IsConsumed
### Syntax
obj.IsConsumed()
### Returns
<dl>
<dt>consume
<dd>''Boolean''
<dd>Returns true if the item is set to consume on use.
</dl>


## .IsCopyable
### Syntax
obj.IsCopyable()
### Returns
<dl>
<dt>copyable
<dd>''Boolean''
<dd>Returns true if the item is flagged so others can copy it.
</dl>

## .IsEditable
### Syntax
obj.IsEditable()
### Returns
<dl>
<dt>editable
<dd>''Boolean''
<dd>Returns true if the item is flagged to be edited by others.
</dl>

## .IsOnCooldown
### Syntax
obj.IsOnCooldown()
### Returns
<dl>
<dt>cooldown
<dd>''Boolean''
<dd>Returns true if the item is currently on cooldown.
</dl>