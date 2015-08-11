## Syntax:

stack.GetInstanceCount([number])

## Arguments:

stack.GetInstanceCount() has one argument.

--------------------<dl>
<dt>number
<dd>''Number''
<dd>The instance in the current stack you wish to count. This depend son the stack order you set when creating the advanced item.
</dl>


## Returns:
<dl>
<dt>instanceCount
<dd>''Number''
<dd>This is a count of how many different there are of the specified instance of an advanced item in a single stack.
</dl>

## Example:
>  `local cnt = stack.GetInstanceCount(1)`

>  `print(cnt)`
