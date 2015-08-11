## Syntax:

GHI_PickupContainerItem(containerGuid, containerSlot) 

## Arguments:

GHI_PickupContainerItem()  has 2 required arguments.

<dl>
<dt>containerGuid
<dd>''String''
<dd>The GUID of the item you wish to pick up.
<dt>containerSlot
<dd>''Number''
<dd>The slot number in the container the item being picked up is in.
</dl>

## Example:
> `local bag, slot = stack.GetContainerGuid(), stack.GetContainerSlot()`

> `GHI_PickupContainerItem(bag,slot)`
