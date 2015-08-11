## Syntax:

GHI_GetCurrentTemperature()

## Arguments:

GHI_GetCurrentTemperature() has no arguments.

## Returns:
<dl>
<dt>temperature
<dd>''number''
<dd>Returns the current temperature of the zone the player is in. The current time of the day is taken into account, as well as if the player is indoors or swimming.

</dl>

## Example:
>  `print(GHI_GetCurrentTemperature())`

This script prints the current temperature of the zone.