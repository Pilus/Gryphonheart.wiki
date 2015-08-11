## Syntax:
GHI_GenerateLink(guid)

## Arguments:

GHI_GenerateLink has 1 required argument.
<dl>
<dt>guid
<dd>''String''
<dd>The GUID of the item you want to link.
</dl>

## Returns:
<dl><dt>time
<dd>''String''
<dd>A string that will inster a link for a GHI item. </dl>

## Example:
> `local link = GHI_GenerateLink("4C2CA_1D2EC09")`

> `print(link)`

This script will print the link to the chat log.