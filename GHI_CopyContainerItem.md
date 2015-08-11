## Syntax:

GHI_CopyContainerItem(containerGuid, containerSlot, amount)

## Arguments:

GHI_CopyContainerItem() has 3 required arguments.

<dl>
<dt>containerGuid
<dd>''String''
<dd>The GUID of the container the item you wish to copy is in.
<dt> containerSlot
<dd>''Number''
<dd>The slot number of the item you wish to copy, within the bag stated before.
<dt>amount
<dd>''Number''
<dd>The amount of copies to make of the item in the slot specified.
</dl>


## Example:
> ` local bag, slot = "12345_67890", 1`

> ` GHI_CopyContainerItem(bag,slot,5)`

This script makes 5 copies of the item in the specified location.