## Syntax:

GHI_AnimBuffCastTexture(texture, effectDuration, startingColor, endingColor)

## Arguments:

GHI_AnimBuffCastTexture() has two required arguments and two optional arguments.

<dl>
<dt>texture
<dd>''String''
<dd>A path to the image you wish to use for the animation.
<dt>effectDuration
<dd>''Number''
<dd>The total time the animation lasts.
<dt>startingColor
<dd>''Table or String''
<dd>This argument will tint the color of the image to this color. If no tint is desired, make this value nil or fully white. Takes an color table of RGB Values ranging from 0 to 1, or a color from the following list.
(RGB value listed for reference):
<ul>
<li>red = { r = 1, g = 0.0, b = 0.0 },
<li>white = { r = 1, g = 1, b = 1 },
<li>yellow = { r = 1, g = 1, b = 0.0 },
<li>gold = { r = 0.5, g = 0.5, b = 0.0 },
<li>green = { r = 0.0, g = 1, b = 0.0 },
<li>green2 = { r = 0.0, g = 0.5, b = 0.0 },
<li>blue = { r = 0.0, g = 0.0, b = 1 },
<li>blue2 = { r = 0.0, g = 0.0, b = 0.5 },
<li>purple = { r = 0.5, g = 0.0, b = 0.5 },
<li>teal = { r = 0.0, g = 0.5, b = 0.5 },
<li>orange = { r = 0.8, g = 0.4, b = 0.0 },
<li>Lgreen = { r = 0.4, g = 0.8, b = 0.0 },
<li>Lblue = { r = 0.0, g = 0.4, b = 0.8 },
<li>Dgreen = { r = 0.0, g = 0.8, b = 0.4 },
<li>Pink = { r = 0.8, g = 0.0, b = 0.4 },
<li>Dblue = { r = 0.4, g = 0.0, b = 0.8 },
<li>brown = { r = 0.5, g = 0.0, b = 0.0 },
<li>gray = { r = 0.5, g = 0.5, b = 0.5 },
<li>black = { r = 0, g = 0, b = 0 },
</ul>
<dt>endingColor
<dd>''Table or String''
<dd>This argument will tint the color of the image to this color at the end of the animation. The image will fade over time form the starting color to this color. If no change is desired, make this value nil.
</dl>

## Aliases:
None

## Example:
>  `local texture = "spells\\aspect_beast"`

> `local effectDuration = 5`

> `local startingColor = "blue"`

> `local endingColor = "red"`

> 

> `GHI_AnimBuffCastTexture(texture,effectDuration,startingColor,endingColor)`