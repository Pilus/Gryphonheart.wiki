## Syntax:

stack.SetAttribute(attributeName, value, itemInstanceIndex)

'''Note:''' This should be used with an attribute defined in the item interface.

## Arguments:

stack.SetAttribute() has 2 required arguments and 1 optional argument

<dl>
<dt>attributeName
<dd>''String''
<dd>The number you wish to increase the instance stack by.
<dt>value
<dd>''Any''
<dd>The contents of the attribute.
<dt>itemInstanceIndex
<dd>''number''
<dd>The number item instance.
</dl>

## Example:
> `local strRate = UnitStat("player", 1)`

> `stack.SetAttribute("str", strRate)`

> `print("Strength: "..strRate)`
