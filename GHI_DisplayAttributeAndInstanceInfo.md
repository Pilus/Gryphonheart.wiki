## Syntax:

GHI_DisplayAttributeAndInstanceInfo(containerGuid, containerSlot)

## Arguments:

GHI_DisplayAttributeAndInstanceInfo() has 2 required arguments.

<dl>
<dt>containerGuid
<dd>''String''
<dd>The GUID of the container the item you wish to query is in.
<dt> containerSlot
<dd>''Number''
<dd>The slot number of the item you wish to query, within the bag stated before.
</dl>


## Example:
> ` local item = stack.GetItemGuid()`

> ` local bag,slot = GHI_FindOneItem(item)`

> ` GHI_DisplayAttributeAndInstanceInfo(bag,slot)`

This script opens the attribute editing window for the item.