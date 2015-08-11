## Syntax:

GHI_GetContainerInfo(containerGuid) 

## Arguments:

GHI_GetContainerInfo(containerGuid)  has 1 required argument.

<dl>
<dt>containerGuid
<dd>''String''
<dd>The GUID of the container you wish to find info on
</dl>

## Returns:
<dl>
<dt>slots
<dd>''Number''
<dd>The number of slots the bag has.
<dt>icon
<dd>''String''
<dd>The icon that represents the bag.
</dl>

## Example:
> `local itemGUID = stack.GetContainerGuid()`

> `local slots, icon = GHI_GetContainerInfo(itemGUID)`

> `print(slots,icon)`
