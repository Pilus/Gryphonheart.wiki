## Syntax:

 obj = GHI_Position()<br>
 obj.function()

## Functions:
<h3>GetCoor(unit, decimal)</h3>
#### Arguments
<dl>
<dt>unit
<dd>''String, UnitID [http://wowprogramming.com/docs/api_types#unitID]''
<dd>A This specifies the unit you wish to find the coordinates for. If nil then it will use the player.
<dt>decimal  [optiona]
<dd>''number''
<dd>This specifies how many decimal places to round the coordinates off to.  If left blank it does nto round the position.
</dl>

#### Returns
Returns separate variables.
<dl>
<dt>x
<dd>''Number''
<dd>The X coordinate in the GHI coordinate system (in meters)
<dt>y
<dd>''Number''
<dd>The Y coordinate in the GHI coordinate system (in meters)
<dt>world
<dd>''Number''
<dd>The World the player is on. 1 for Azeroth, 2 for Outland.
</dl>
<hr>

### GetPlayerPos(decimal)
####Arguments
<dl>
<dt>decimal  [optional]
<dd>''number''
<dd>This specifies how many decimal places to round the coordinates off to. If left blank it does nto round the position.
</dl>
<h4>Returns</h4>
Returns the player's position in a Table.
<dl>
<dt>x
<dd>''Number''
<dd>The X coordinate in the GHI coordinate system
<dt>y
<dd>''Number''
<dd>The Y coordinate in the GHI coordinate system
<dt>world
<dd>''Number''
<dd>The World the player is on. 1 for Azeroth, 2 for Outland.
</dl>
<hr>

#### IsPosWithinRange(positon,range)
### Arguments
<dl><dt>position
<dd>''Table''
<dd>Contains a table of coordinates that contains the following.
 <dl><dt>x
 <dd>''Number''
 <dd>The X coordinate in the GHI coordinate system
 <dt>y
 <dd>''Number''
 <dd>The Y coordinate in the GHI coordinate system
 <dt>world
 <dd>''Number''
 <dd>The World the player is on. 1 for Azeroth, 2 for Outland.</dl>
 <dt>range
 <dd>''Number''
 <dd>Range from the specified coordinates. Must be at least 1.</dl>

### Returns
Returns true OR false.
## Example:
> `local obj = GHI_Position()`

> `local tarX, tarY, tarWorld = obj.GetCoor("target",10)`

> `local tarPos = {x=tarX,y=tarY,world=tarWorld}`

> `if obj.IsPosWithinRange(tarPos,5) then`

> `   print("You are close enough")`

> `else`

> `   local playPos = {}`

> `   playPos = obj.GetPlayerPos()`

> `   print("You are here:")`

> `   print(playPos.x,playPos.y,playPos.world)`

> `   print("You should be here:")`

> `   print(tarPos.x, tarPos.y, tarPos.world)`

> `end`

This script is usable with a party member. You must be able to track someone on your world map to use it. It will tell you if you are withing 5 meters of your target.