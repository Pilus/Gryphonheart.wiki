## Syntax:

GHI_PlaySound(path, delay)

## Arguments:

GHI_Play Sound has 1 required argument and 1 optional argument.

<dl>
<dt>path
<dd>''String''
<dd>The path to the sound being played. Remember to use double backslashes.
<dt>delay [optional]
<dd>''Number''
<dd>The delay between item use and sound playing in seconds.
</dl>

## Aliases:
None

## Example:

>  `local sound = "sound\\music\\zonemusic\\northrend\\northrendtransport\\nr_northrendtransportgeneralday"`

>  `GHI_PlaySound(sound,10)`

This script plays the specified sound after a 10 second delay.