## Syntax:

GHI_PlayAreaSound(path, range, delay)

## Arguments:

GHI_PlayAreaSound has 2 required arguments and 1 optional argument.

<dl>
<dt>path
<dd>''String''
<dd>The path to the sound being played. Remember to use double backslashes.
<dt>range
<dd>''Number''
<dd>The range in which the sound can be hard measured in meters / yards.
<dt>delay [optional]
<dd>''Number''
<dd>The delay between item use and sound playing in seconds.
</dl>

## Aliases:
None

## Example:

>  `local sound = "sound\\music\\zonemusic\\northrend\\northrendtransport\\nr_northrendtransportgeneralday";`

>  `GHI_PlayAreaSound(sound, 20, 10);`

This script plays the specified sound in a 20 meter / yard radius after a 10 second delay.