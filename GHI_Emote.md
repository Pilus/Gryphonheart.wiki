### Syntax:
GHI_Emote(text, delay, target[, evtManualItemGuid])

### Arguments:

GHI_Emote has 1 required argument and 3 optional arguments.

----
<dl>
<dt>text  
<dd>''(String)''
<dd>This is the text of your emote.
<dt>delay  [optional]
<dd>''(Number)''
<dd>This is the time you wish to delay the emote by counted in seconds.
<dt>target [optional]  
<dd>''(String)''
<dd>This is automatically supplied by the game client. It uses your currently targeted unit as the receiver of your standard emote.
<dt>evtManualItemGuid [optional]  
<dd>''(String)''
<dd>If you wish the item to use another item as the target for the %L variable then enter it here.
</dl>

### Aliases:
<ul>
  <li>GHI_DoEmote()
  <li>emote()
  <li>DoEmote()
</ul>

### Example:
>   `GHI_Emote(""wave"",0);`

This script should cause you to wave.

>   `if  UnitExists(""target"") then`

>     `GHI_Emote(""waves eagerly at %t."",5);`

>   `else`

>     `GHI_Emote(""waves eagerly."",5);`

>   `end`

This script checks if you are targeting then does a custom emote after a wait of 5 seconds.
>   `GHI_Emote(""presses a few buttons on his %L"")`

This script will replace %L with the item's name and do this emote with no delay.