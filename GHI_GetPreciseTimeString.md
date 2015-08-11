## Syntax:

GHI_GetPreciseTimeString(secs)

## Arguments:

GHI_GetPreciseTimeString has 1 required argument.
<dl>
<dt>secs
<dd>''Number''
<dd>The time in seconds.
</dl>

## Returns:
<dl><dt>time
<dd>''String''
<dd>A descriptive string of time in minutes & seconds. It outputs in this format '''(mm:ss)'''</dl>

## Example:
> `local time = GHI_GetPreciseTimeString(500)`

> `print(time)`

This script will print the number of seconds entered as a time string.