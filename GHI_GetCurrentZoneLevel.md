## Syntax:

GHI_GetCurrentZoneLevel()

## Arguments:

GHI_GetCurrentZoneLevel has no arguments.


## Returns:
<dl><dt>lvlMin
<dd>''Number''
<dd>The lowest suggested questing level of the specified zone.
<dt>lvlMax
<dd>''Number''
<dd>The highest suggested questing level of the specified zone.</dl>

## Example:
> `local zoneName = GetRealZoneText()`

> `local lvlMin, lvlMax = GHI_GetCurrentZoneLevel()`

> `print(zoneName,"Level: "..lvlMin.." - "..lvlMax)`

This script prints the current zone's level range to the chat log, in a slightly different manner than the one in GHI_GetZoneLevel().