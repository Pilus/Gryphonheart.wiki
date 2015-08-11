## Syntax:

GHI_SetSelectItemCursor(clickFunction, clearFunction, identifier) 

## Arguments:

GHI_SetCursor has 3 optional arguments.

<dl>
<dt>clickFunction
<dd>''Function''
<dd>This is a function to happen when the UI is clicked by the user while the cursor is active.
<dt>clearFunction
<dd>''Function''
<dd>This is a function declared to happen if the user right clicks to clear the cursor.
<dt>identifier
<dd>''string''
<dd>An additional argument passed to the cursor.
</dl>

## Internal Arguments:

GHI_SetCursor() has 2 arguments that passed to the cursor's functions automatically.

<dl>
<dt>GUID
<dd>''String''
<dd>This is the selected item's GUID.
<dt>frame
<dd>''table''
<dd>This is the frame in which the selected item is located.
</dl>

## Example:
> `local iconFind = function(id)`

> `       local name ,icon = GHI_GetItemInfo(id);`

> `      print(icon)`

> `end`

> `GHI_SetSelectItemCursor(iconFind)`

This script sets the cursor to select an item and when clicked prints the item's icon path to the chat window.