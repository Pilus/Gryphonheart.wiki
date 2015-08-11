## Syntax:
GHI_ShowBook(itemContainerGuid, itemContainerSlot, title, pages, material, font, normalSize, h1Size, h2Size, h1Font, h2Font, extraMat, coverTable)

## Arguments:

GHI_ShowBook has 4 required argument and 9 optional arguments.

<dl>
<dt>itemContainerGuid
<dd>''String''
<dd>The container GUID of the book, best found using " stack.GetContainerGuid() "
<dt>itemContainerSlot
<dd>''Number''
<dd>The slot number of the book, best found using " stack.GetContainerSlot() "
<dt>title
<dd>''String''
<dd>Title of the book that displays in the header bar of the book window.
<dt>pages
<dd>''Table''
<dd>This is a table of strings of text that includes the desired text for the book page. This text must contain strict HTML markup. It may include alignment attributes and other elements allowed in the SimpleHTML[http://www.wowwiki.com/UIOBJECT_SimpleHTML] object. Each page should be a separate entry in the table. When entering this text use double brackets instead of quotes.
<br/>
<br/><b>Example:</b>

<br/>&lt;HTML&gt;
 <br/>  &lt;BODY&gt;
 <br/>    &lt;H1 align="center"&gt;Heading&lt;/H1&gt;
 <br/>    &lt;P&gt;&lt;/P&gt;
 <br/>    &lt;H2&gt;Sub Heading&lt;/H2&gt;
 <br/>    &lt;P&gt;Body Text&lt;/P&gt;
 <br/>  &lt;/BODY&gt;
 <br/>&lt;/HTML&gt;
<dt>material  [optional]
<dd>''String''
<dd>This is a string with the name of the texture to display for the book. Choose from:
<ul>
<li>Bronze
<li>Marble
<li>Parchment
<li>Silver
<li>Stone
<li>Valentine
</ul>
<dt>font  [optional]
<dd>''string''
<dd>This is a string with the name of the font for the book. Choose from:
<table alighn="center">
<tr valign="top">
<td>
<ul>
<li>Morpheus  '''[UI Standard]'''
<li>Frizqt  '''[UI Standard]'''
<li>Arialn  '''[UI Standard]'''
<li>Skurri  '''[UI Standard]'''
<li>Allura
<li>Astloch
<li>Audiowide
<li>Badscript
<li>Renaissance
<li>Blkchcry
<li>Butcherman
<li>Condiment
<li>Fredericka
<li>Frijole
<li>GochiHand
<li>GreatVibes
<li>IMFellEnglish
<li>Nightshade
</ul>
</td>
<td>
<ul>
<li>Killigrew
<li>Alfabatix
<li>Holy Empire
<li>Alako
<li>LovedbytheKing
<li>LoversQuarrel
<li>Metamorphous
<li>Miltonian
<li>Miniver
<li>Norican
<li>Nosifer
<li>Novacut
<li>OleoScript
<li>Rayando
<li>Sarina
<li>Shojumaru
<li>Sniglet
<li>TradeWinds
</ul>
</td>
</tr>
</table>
<dt>normalSize [optional]
<dd>''Number''
<dd>Size of the normal body text of the book.
<dt>h1Size [optional]
<dd>''Number''  
<dd>Size of the largest heading text of the book.
<dt>h2Size [optional]
<dd>''Number''  
<dd>Size of the sub-heading of the book.
<dt>h1Font [optional]
<dd>''string''
<dd>This is a string with the name of the font for the H1 tags. See font entry for list of fonts.
<dt>h2Font [optional]
<dd>''string''
<dd>This is a string with the name of the font for the H2 tags.
<dt>extraMat [optional]
<dd>''String''
<dd>This is a string with the name of the additional to display for the book. Choose from:
<ul>
<li>Vellum
<li>Auction
<li>Winter
<li>Orc
<li>Tauren
<li>Forsaken
<li>Illidari
</ul>
These extra materials are available in the standard UI. There are additional materials available to the scripting environment in the form of the class talent backgrounds pre-Mists of Pandaria. To use these construct the material like this example:
"ClassSpec" with the first letter of each capitalized.

When using Extra Materials, it is best to set Parchment as the material for Vellum, Auction, Winter, Orc, Tauren, and Forsaken. Stone is the recommended material for all others, including Illidari and the class spec materials.
<dt>coverTable [optional]
<dd>''Table''
<dd> A specially constructed table used to produce a cover when a book is opened.
  cover = {
    bg = "String",
  -- This is a string telling it which background to use.
    bgColor = "String or Table",
  -- a string of the color name or a RGB table to set the background tint.
    logo = "String or Number",
  -- This is a image path or number for a guild logo
    color = "String or Table"
  -- Same as bgColor, but for the logo and title text.
  }
The cover will automatically display the book's title along with the logo on the front cover of the book.

Here is a list of available cover backgrounds.
<ul>
<li>Fabric1
<li>Fabric2
<li>Fabric3
<li>Leather1
<li>Leather2
<li>Leather3
<li>Hide
<Li>Reptile
</ul>
</dl>

## Aliases:
None

## Example:
> `local title = "Sample Book: Sample Sub-Title"`

> `local material = "Stone"`

> `local font = "Frizqt"`

> `local n = 15`

> `local h1 = 24`

> `local h2 = nil`

> `local h1Font = "Morpheus"`

> `local h2Font = nil`

> `local extraMat = "WarriorArms"`


> `local cover = {`

> `    bg = "Reptile",`

> `    bgColor = "blue",`

> `    logo = "Interface\\Timer\\Alliance-Logo",`

> `    color = "yellow",`

> `}`

> `local pages = {`

> `    [[<HTML><BODY>`

> `    <BR/>`

> `    <H1 align="center">Sample Book</H1>`

> `    <P align="right">Sample right aligned text.</P>`

> `    <P align="left">Sample left aligned text.</P>`

> `    <P align="center">Sample center aligned Text.</P>`

> `    </BODY></HTML>]],`

> `    [[<HTML><BODY>`

> `    <BR/>`

> `    <H1 align="center">Sample Image</H1>`

> `    <BR/>`

> `    <img src="Interface/TAXIFRAME/Taximap870" width="256" height="256" align="center"/>``

> `    <BR/>`

> `    <H1 align="center">Sample Logo</H1>`

> `    <BR/>`

> `    <P><Icon,44,c></P>
> `    </BODY></HTML>]],`

> `}`

> `GHI_ShowBook(stack.GetContainerGuid(), stack.GetContainerSlot(), title, pages, material, font, n, h1, h2, h1Font, h2Font, extraMat, cover) `