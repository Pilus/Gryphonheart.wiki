# Syntax:

GHI_GetCurrentZoneClimate()

## Arguments:

GHI_GetCurrentZoneClimate has no arguments.

## Returns:

<dl><dt>zoneData.climate
<dd>''String''
<dd>The climate type of the zone. Can be one of the following:
<ul><li>mountain
<li>forest
<li>plain
<li>jungle
<li>highland
<li>swamp
<li>cold_forest
<li>indoor_city
<li>wasteland
<li>desert</ul>
<dt>climate.dayTemp
<dd>''Number''
<dd> Temperature during the day in this climate. Ranges from -25 to 40.
<dt>climate.nightTemp
<dd>''Number''
<dd> Temperature at night in this climate. Ranges from -25 to 40.
<dt>climate.indoor
<dd>''Number''
<dd> Temperature indoors in this climate. Ranges from -25 to 40.
<dt>climate.humidity
<dd>''String''
<dd>The humidity level of the climate. It can be Low, Medium, or High.
<dt>climate.precipitation
<dd>''String''
<dd>The type of precipitation that commonly occurs in the climate. Can be from the following list.
<ul><li> nil
<li>snow
<li>rain
<li>sandstorm</ul>
</dl>

## Example:
> `local zoneName = GetRealZoneText();`

> ` local zoneClimate, zoneDayTemp, zoneNightTemp, zoneIndoor, zoneHumid, zonePrecip = GHI_GetCurrentZoneClimate();`

> ` local culrPrecip, stayIndoors`

> `   if zonePrecip == "" then`

> `     currPrecip = "Not weather patterns are forecast for today."`

> `     stayIndoors = "Enjoy the weather outside."`

> `   else`

> `     currPrecip = "There is a chance of "..zonePrecip.." today."`

> `     stayIndoors = "We recommend staying indoors. Where you should remain at a comfortable temperature of "..zoneIndoor`

> `   end`

> ` print("Welcome to "..zoneName..".",`

> ` "The temperatures range from "..zoneDayTemp.." in the day to "..zoneNightTemp.." at night.",`

> ` "The current humidity level is "..zoneHumid..".",`

> ` currPrecip,`

> ` stayIndoors)``

This script forecasts the weather for the zone you are currently in. This is similar to the one in GHI_GetZoneClimate, but calls the zone information with the GHI_GetCurrentZoneClimate() function instead.