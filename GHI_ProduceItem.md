## Syntax:

GHI_ProduceItem(guid, amount[, containerGuid])

## Arguments:

GHI_ProduceItem has 2 required arguments and 1 optional argument.

<dl>
<dt>guid
<dd>''String''
<dd>The GUID of the item to be produced. You can find this by using the inspect tool in the GHI backpack.
<dt>amount
<dd>''Number''
<dd>The amount of the item to produce.
<dt>containerGuid  [optional]
<dd>''String''
<dd>The GUID of a container you would like the items produced in, else they will be produced in the main GHI backpack.
</dl>

## Aliases:
None

## Example:
>  `GHI_ProduceItem("1234567", 1, "9876543")`

This script produces one of the item GUID 1234567 in the bag with the GUID 9876543.