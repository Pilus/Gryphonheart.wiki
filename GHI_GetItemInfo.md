## Syntax:

GHI_GetItemInfo(itemGuid) 

## Arguments:

GHI_GetItemInfo(itemGuid)  has 1 required argument.

<dl>
<dt>itemGuid
<dd>''String''
<dd>The GUID of the item you wish to find cooldown of.
</dl>

## Returns:
<dl>
<dt>Name
<dd>''String''
<dd>The item's name.
<dt>Icon
<dd>''String''
<dd>The item's icon path.
<dt>Quality
<dd>''Number''
<dd>The Quality of the item, 0 being grey, 1 being white, etc.
<dt>Stack Size
<dd>''Number''
<dd>maximum stack size of an item.
</dl>

## Example:
> `local name, icon, quality, stacksize = GHI_GetItemInfo(stack.GetItemGuid())`

> `print( name,icon,quality, stacksize)`
