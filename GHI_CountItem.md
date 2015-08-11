## Syntax:

GHI_CountItem(itemGuid) 

## Arguments:

GHI_CountItem(itemGuid)  has 1 required argument.

<dl>
<dt>itemGuid
<dd>''String''
<dd>The GUID of the item you wish to count.
</dl>

## Returns:
<dl>
<dt>count
<dd>''Number''
<dd>The amount of the specified item found.
</dl>

## Example:
> `local itemCount = GHI_CountItem("12345_67890")`

> `if itemCount >= 1 then`

> `   print("Item Found!")`

> `end`
