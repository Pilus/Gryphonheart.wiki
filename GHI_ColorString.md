## Syntax:
GHI_ColorString(s,r,g,b)

## Arguments:

GHI_GenerateLink has 4 required arguments
<dl>
<dt>s
<dd>''String''
<dd>The string of text you wish to color.
<dt>r
<dd>''Number''
<dd>The decimal value of Red to color the string with.
<dt>g
<dd>''Number''
<dd>The decimal value of Green to color the string with.
<dt>b
<dd>''Number''
<dd>The decimal value of Blue to color the string with.
</dl>

## Returns:
<dl><dt>cs
<dd>''String''
<dd>The string entered with escapee codes to color it according to the RGB Values entered.</dl>

## Example:
> `local cs = GHI_ColorString("Hello!",0.5,0.1,0.5)`

> `print(cs)`

This script will print "Hello!" in purple.