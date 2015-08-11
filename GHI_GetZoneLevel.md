## Syntax:

GHI_GetZoneLevel(zoneName)

## Arguments:

GHI_GetZoneLevel has 1 optional argument.
<dl>
<dt>zoneName
<dd>''String''
<dd>The name of the zone you are trying determine the level range for. If unspecified it will use the current zone.
</dl>

## Returns:
<dl><dt>lvlMin
<dd>''Number''
<dd>The lowest suggested questing level of the specified zone.
<dt>lvlMax
<dd>''Number''
<dd>The highest suggested questing level of the specified zone.</dl>

## Example:
> `local zoneName = GetRealZoneText()`

> `local lvlMin, lvlMax = GHI_GetZoneLevel(zoneName)`

> `print(zoneName,"Level: "..lvlMin.." - "..lvlMax)`

This script will print the zone name and level range to your chat log.