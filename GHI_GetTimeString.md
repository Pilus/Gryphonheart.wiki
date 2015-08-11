## Syntax:

GHI_GetTimeString(secs)

## Arguments:

GHI_GetTimeString has 1 required argument.
<dl>
<dt>secs
<dd>''Number''
<dd>The time in seconds.
</dl>

## Returns:
<dl><dt>time
<dd>''String''
<dd>A descriptive string of time in days, hours, minutes or seconds.</dl>

## Example:
> `local time = GHI_GetTimeString(500)`

> `print(time)`

This script will print the number of seconds entered as a time string.