## Syntax:

stack.GetPosition()

## Arguments:

stack.GetPosition() has no arguments.

## Returns:
<dl>
<dt>bag
<dd>''String OR Number''
<dd>The bag the item is in. If it is in the main backpack it will be a three digit number. 101 is the first bag screen, etc. If it is in an item bag it will return the item GUID.
<dt>slot
<dd>''Number''
<dd>Returns the slot number the item resides in. Slots are numbered right to left, bottom to top.
</dl>

## Example:
>  `local bag,slot = stack.GetPosition()`

>  `print("Item position: "..bag..", "..slot)`
