## Syntax:

GHI_SendChatMessage(text, chatType, language, channel, delay[, evtManualItemGuid])

## Arguments:

GHI_SendChatMessage has 1 required argument and 5 optional arguments.

<dl>
<dt>text
<dd>''String''
<dd>The message to be sent.
<dt>chatType  [optional]
<dd>''String''
<dd>This is the type of chat being done. if none is specified it defaults to SAY. You can find reference for this at www.wowprogramming.com[http://wowprogramming.com/docs/api/SendChatMessage]
<dt>language  [optional]
<dd>''String''
<dd>This is the language the message is to be spoken in. If none is specified it defaults to the faction language.
<dt>channel  [optional]
<dd>''String''
<dd>This is the channel to send the message to or the target of a whisper.
<dt>delay  [optional]
<dd>''Number''  
<dd>This is a delay between use and the chat message being sent, measured in seconds.
<dt>evtManualItemGuid [optional]  
<dd>''(String)''
<dd>If you wish the item to use another item as the target for the %L variable then enter it here.
</dl>

## Aliases:
<ul>
<li>SendChatMessage()
</ul>

## Example:
>  `local message = "Run Away! The %L is about to explode."`

>  `GHI_SendChatMessage(message, "RAID_WARNING", "Gnomish", nil, 5)`

This script announces to the raid, in Gnomish, that the item is about to explode