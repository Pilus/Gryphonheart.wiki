##  .AddSimpleAction
### Syntax
obj.AddSimpleAction(action)
### Arguments
<dl>
<dt>action
<dd>''Table''
<dd>A table containing the action data.
</dl>


## .IncreaseVersion
### Syntax
obj.IncreaseVersion()
=## Notes=
'''Call this when done editing an item within a script to increase the version as a normal edit would.'''

## .RemoveSimpleAction
### Syntax
obj.RemoveSimpleAction(index)
### Arguments
<dl>
<dt>index
<dd>''Number''
<dd>The index number of the simple action you want to remove.
</dl>

## .Save
### Syntax
obj.Save()
### Arguments
<dl>
<dt>destGuid
<dd>''String''
<dd>The GUID of the bag you wish to create the item in. If blank it will create it in the main backpack.
</dl>
=## Notes=
'''This function is called after all other functions and you are ready for a script created item to appear in the backpack'''

## .SetComment
### Syntax
obj.SetComment(comment)
### Arguments
<dl>
<dt>comment
<dd>''String''
<dd>The Yellow text line of the item.
</dl>

## .SetConsumed
### Syntax
obj.SetConsumed(consumed)
### Arguments
<dl>
<dt>consumed
<dd>''Boolean''
<dd>Flags the item to be consumed on use. If not set it defaults to false.
</dl>

## .SetCooldown
### Syntax
obj.SetCooldown(secs)
### Arguments
<dl>
<dt>secs
<dd>''Number''
<dd>The time, in seconds, that is the length of the cooldown. If not set it defaults to 1.
</dl>

## .SetCopyable
### Syntax
obj.SetCopyable(copyable)
### Arguments
<dl>
<dt>copyable
<dd>''Boolean''
<dd>Flags the item to be able to be copied by anyone. Defaults to false.
</dl>

## .SetEditable
### Syntax
obj.SetEditable(editable)
### Arguments
<dl>
<dt>editable
<dd>''Booleans''
<dd>Flags the item to be edited by anyone. Defaults to false.
</dl>

## .SetIcon
### Syntax
obj.SetIcon(iconPath)
### Arguments
<dl>
<dt>iconPath
<dd>''String''
<dd>The icon path for the item. Make sure to use double \ when manually entering the path.
</dl>

## .SetLastCastTime
### Syntax
obj.SetLastCastTime(time)
### Arguments
<dl>
<dt>time
<dd>''Number''
<dd>The time you wish to set for the previous cast time of the item. Enter manually, or use an in game function to find the time.[http://wowprogramming.com/docs/api/time][http://wowprogramming.com/docs/api/GetTime]
</dl>

## .SetName
### Syntax
obj.SetName (name)
### Arguments
<dl>
<dt>name
<dd>''String''
<dd>The name if the item.
</dl>

## .SetQuality
### Syntax
obj.SetQuality(quality)
### Arguments
<dl>
<dt>quality
<dd>''Number''
<dd>From 0 to 6. 0 being Grey items, 6 being Heirloom
</dl>

## .SetStackSize
### Syntax
obj.SetStackSize (size)
### Arguments
<dl>
<dt>size
<dd>''Number''
<dd>The number you wish the item to stack to.
</dl>
### Notes
'''Setting this while creating an item will create copies equal to the stack size.'''

## .SetUseText
### Syntax
obj.SetUseText(useText)
### Arguments
<dl>
<dt>useText
<dd>''String''
<dd>The Green on use text of the item.
</dl>

## .SetWhite1
### Syntax
obj.SetWhite1(white1)
### Arguments
<dl>
<dt>white1
<dd>''String''
<dd>The first line of white text of the item.
</dl>

## .SetWhite2
### Syntax
obj.SetWhite2(white2)
### Arguments
<dl>
<dt>white2
<dd>''String''
<dd>The second line of white text of the item.
</dl>