## Syntax:

stack.GetAttribute(attributeName, itemInstanceIndex)

'''Note:''' This should be used with an attribute defined in the item interface.

## Arguments:

stack.GetAttribute() has 1 required argument and 1 optional argument

<dl>
<dt>attributeName
<dd>''String''
<dd>The number you wish to increase the instance stack by.
<dt>itemInstanceIndex
<dd>''number''
<dd>The number item instance.
</dl>

## Returns:
<dl>
<dt>attribute
<dd>''Any''
<dd>The contents of the attribute.
</dl>

## Example:
> `local value = stack.GetAttribute("str")`

> `print(value)`

This script will get the contents of the attribute "str" and print it.