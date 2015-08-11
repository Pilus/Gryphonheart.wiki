## Syntax:

GHI_SetCursor(cursorType, cursorDetail, onClearFunc, onOverlayClickFunc, ...)

## Arguments:

GHI_SetCursor has 1 required argument and 3 optional argument.

<dl>
<dt>cursorType
<dd>''String''
<dd>This is the texture for the cursor. Following is a list of available cursors:
<table border="1" cellpadding="2"><tr bgcolor="#cccccc"><td>NORMAL_CURSOR</td>
<td>ATTACK_CURSOR</td>
<td>ATTACK_ERROR_CURSOR</td>
<td>BUY_CURSOR</td>
<td>BUY_ERROR_CURSOR</td></tr><tr>
<td>CAST_CURSOR</td>
<td>CAST_ERROR_CURSOR</td>
<td>GATHER_CURSOR</td>
<td>GATHER_ERROR_CURSOR</td>
<td>INNKEEPER_CURSOR</td></tr><tr bgcolor="#cccccc">
<td>INNKEEPER_ERROR_CURSOR</td>
<td>INSPECT_CURSOR</td>
<td>INSPECT_ERROR_CURSOR</td>
<td>INTERACT_CURSOR</td>
<td>INTERACT_ERROR_CURSOR</td></tr><tr>
<td>ITEM_CURSOR</td>
<td>ITEM_ERROR_CURSOR</td>
<td>LOCK_CURSOR</td>
<td>LOCK_ERROR_CURSOR</td>
<td>LOOT_ALL_CURSOR</td></tr><tr bgcolor="#cccccc">
<td>LOOT_ALL_ERROR_CURSOR</td>
<td>MAIL_CURSOR</td>
<td>MAIL_ERROR_CURSOR</td>
<td>MINE_CURSOR</td>
<td>MINE_ERROR_CURSOR</td></tr><tr>
<td>PICKUP_CURSOR</td>
<td>PICKUP_ERROR_CURSOR</td>
<td>POINT_CURSOR</td>
<td>POINT_ERROR_CURSOR</td>
<td>QUEST_CURSOR</td></tr><tr bgcolor="#cccccc">
<td>QUEST_ERROR_CURSOR</td>
<td>REPAIRNPC_CURSOR</td>
<td>REPAIRNPC_ERROR_CURSOR</td>
<td>REPAIR_CURSOR</td>
<td>REPAIR_ERROR_CURSOR</td></tr><tr>
<td>SKIN_ALLIANCE_CURSOR</td>
<td>SKIN_ALLIANCE_ERROR_CURSOR</td>
<td>SKIN_CURSOR</td>
<td>SKIN_ERROR_CURSOR</td>
<td>SKIN_HORDE_CURSOR</td></tr><tr bgcolor="#cccccc">
<td>SKIN_HORDE_ERROR_CURSOR</td>
<td>SPEAK_CURSOR</td>
<td>SPEAK_ERROR_CURSOR</td>
<td>TAXI_CURSOR</td>
<td>TAXI_ERROR_CURSOR</td></tr><tr>
<td>TRAINER_CURSOR</td>
<td>TRAINER_ERROR_CURSOR</td>
<td>ITEM</td></tr></table>
<dt>cursorDetail
<dd>''String''
<dd>This is a special texture for the GHI Item cursor texture. It is an icon texture.
<dt>conClearFunc
<dd>''Function''
<dd>This is a function declared to happen if the user right clicks to clear the cursor.
<dt>onOverlayClickFunc
<dd>''Function''
<dd>This is a function to happen when the UI is clicked by the user while the cursor is active.
</dl>

## Example:
> `GHI_SetCursor("QUEST_CURSOR","",nil,function()`

> `    cursorX, cursorY = GetCursorPosition()`

> `    local round = function(numb,digits)`

> `      local shift = 10 ^ digits`

> `      return floor( numb*shift + 0.5 ) / shift`

> `    end`

> `    print("X: "..round(cursorX,0),"Y: "..round(cursorY,0))`

> `    mybutton = CreateFrame("Button","mybutton",UIParent,"UIPanelButtonTemplate")`

> `    mybutton:SetPoint("CENTER",UIParent,"BOTTOMLEFT",round(cursorX,0),round(cursorY,0))`

> `    mybutton:SetWidth(32)`

> `    mybutton:SetHeight(32)`

> `    mybutton:SetScript("OnClick",function() mybutton:Hide() end)`

> `    GHI_ClearCursor()`

> `  end`

> `)`

This script sets the cursor up to get the cursor position on click and create a button on the screen at that location. After the button is created, the cursor is cleared and returned to normal.

Button code borrowed from [Wow Programming](http://wowprogramming.com/docs/api/CreateFrame).