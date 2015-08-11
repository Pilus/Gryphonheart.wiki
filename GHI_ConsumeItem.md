## Syntax:

GHI_ConsumeItem( guid, amount)

## Arguments:

GHI_ConsumeItem has 2 required arguments.

<dl>
<dt>guid
<dd>''String''
<dd>The GUID of the item to be consumed. This can be found by using the inspect tool in the GHI main backpack.
<dt>amount
<dd>''Number''
<dd>This the amount of the specified item to be consumed.
</dl>

## Aliases:
None

## Example:
>  `if GHI_CountItem(1234567) >1 then`

>  `   GHI_ConsumeItem(1234567)`

> `end`

This script checks if you have item GUID 1234567 and more than one. If so it then consumes one of it.