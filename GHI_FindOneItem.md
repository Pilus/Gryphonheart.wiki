## Syntax:

GHI_FindOneItem(itemGuid) 

## Arguments:

GHI_FindOneItem(itemGuid)  has 1 required argument.

<dl>
<dt>itemGuid
<dd>''String''
<dd>The GUID of the item you wish to find. This function will find the first instance of the specified item and not all.
</dl>

## Returns:
<dl>
<dt>bag
<dd>''String''
<dd>The GUID of the bag it is in.
<dt>slot
<dd>''Number''
<dd>The slot number the item is in in the bag.
</dl>

## Example:
> `local item = stack.GetItemGuid()`

> `local bag,slot = GHI_FindOneItem(item)`

> `print("Bag GUID: "..bag,"Slot Number: "..slot)`