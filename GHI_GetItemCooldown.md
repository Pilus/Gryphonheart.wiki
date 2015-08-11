## Syntax:

GHI_GetItemCooldown(itemGuid) 

## Arguments:

GHI_GetItemCooldown(itemGuid)  has 1 required argument.

<dl>
<dt>itemGuid
<dd>''String''
<dd>The GUID of the item you wish to find cooldown of.
</dl>

## Returns:
<dl>
<dt>cooldown
<dd>''Number''
<dd>The cooldown time in seconds.
</dl>

## Example:
> `local itemGUID = stack.GetItemGuid()`

> `local cooldown = GHI_GetItemCooldown(itemGUID)`

> `print(cooldown)`
