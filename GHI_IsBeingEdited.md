## Syntax:

GHI_IsBeingEdited(itemGuid) 

## Arguments:

GHI_IsBeingEdited(itemGuid)  has 1 required argument.

<dl>
<dt>itemGuid
<dd>''String''
<dd>The GUID of the item you wish to check.
</dl>

## Returns:
<dl>
<dt>IsBeingEdited
<dd>''Boolean''
<dd>True if item is currently beign edited, false if not.
</dl>

## Example:
> `local itemGuid = stack.GetItemGuid()`

> `print(GHI_IsBeingEdited(itemGuid) )`

This script will print out the results of testing the editing status of the item.