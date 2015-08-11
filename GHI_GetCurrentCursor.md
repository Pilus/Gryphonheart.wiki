## Syntax:

GHI_GetCurrentCursor()

## Arguments:

None

## Returns:
<dl>
<dt>info
<dd>''Any''
<dd>This function returns additional arguments passed when setting the cursor. It is used to access these arguments in the Click or Clear functions of the cursor that was set.
</dl>

## Example:
> `GHI_SetCursor("QUEST_CURSOR","",nil,function()`

> `local cursorInfo, cursorInfo2 = GHI_GetCurrentCursor()   `

> `print("---------")`

> `print(cursorInfo)`

> `print(cursorInfo2)`

> `GHI_ClearCursor()`

> `  end, "Test", "Test2"`

> `)`

This script sets up the cursor to print the arguments passed to the cursor when clicked.