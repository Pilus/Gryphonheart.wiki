## Syntax:

GHI_ScreenFlash(fadeIn, fadeOut, duration, color)

As of GHI 2.0.12 The following will be available.

GHI_ScreenFlash(fadeIn, fadeOut, duration, color, alpha, texture, blend, repeating)

## Arguments:

GHI_ has 4 required arguments and 4 optional arguments as of GHI 2.0.12

<dl>
<dt>fadeIn
<dd>''Number''
<dd>The time in seconds that the color takes to fade in.
<dt>fadeOut
<dd>''Number''
<dd>The time in seconds that the color takes to fade out.
<dt>duration
<dd>''Number''
<dd>The total time of the action, including fade in and fade out time.
<dt>color
<dd>''Table or String''
<dd>This argument colors the screen flash. If a texture is provided, it will tint the color of the image to this color. if no tint is desired, make this value nil. Takes an color table of RGB Values ranging from 0 to 1, or a color from the following list.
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
<dt>alpha
<dd>''Number''
<dd>Number between 0 (fully transparent) and 1 (fully opaque) that is the transparency of the screen flash.
<dt>texture
<dd>''String''
<dd>A path to the image you wish to use for the screen flash. Mark nil for no texture.
<dt>blend
<dd>''String''
<dd>Mark nil for default blending. (ADD for textures, DISABLE for pure color)
<ul>
<li>''ADD'' --Add the colors of the screen effect to the current view, uses alpha channels for transparency.
<li>''BLEND'' -- blend using alpha channels.
<li>''MOD'' -- Multiplies colors by the screen values, ignores alpha channels.
<li>''ALPHAKEY'' -- Uses black and white information to determine transparency. The closer to white, the more opaque.
<li>''DISABLE'' -- Disables any blending, the texture or color will be fully opaque. Ignores alpha channels.
</ul>
<dt>repeating
<dd>''Number''
<dd>The number of times to repeat the flash. If nil it will only flash once.
</dl>

## Aliases:
None

## Example:
>  `GHI_ScreenFlash(1, 1, 2,{ r = 0.8, g = 0.0, b = 0.4 }) `

This script causes the screen to flash pink.
>
 `GHI_ScreenFlash(1, 1, 2,"teal") `

This script causes the screen to flash teal.