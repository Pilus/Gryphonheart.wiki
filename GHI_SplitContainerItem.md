## Syntax:

GHI_SplitContainerItem(containerGuid, containerSlot, amount) 

## Arguments:

GHI_SplitContainerItem()  has 3 required arguments.

<dl>
<dt>containerGuid
<dd>''String''
<dd>The GUID of the item you wish to find cooldown of.
<dt>containerSlot
<dd>''Number''
<dd>The slot number in the container the item being split is in.
<dt>amount
<dd>''Number''
<dd>How many to split off the stack.
</dl>

## Example:
> `local bag, slot = stack.GetContainerGuid(), stack.GetContainerSlot()`

> `GHI_SplitContainerItem(bag,slot,5)`
