## Syntax:

GHI_Say(text, delay[, evtManualItemGuid])

## Arguments:

GHI_Say has 2 required arguments and 1 optional argument.
----
<dl>
<dt>text
<dd>''(String)''
<dd>This is the text to be said.
<dt>delay
<dd>''(Number)''
<dd>This is the time you wish to delay the emote by counted in seconds.
<dt>evtManualItemGuid [optional]
<dd>''(String)''
<dd>If you wish the item to use another item as the target for the %L variable then enter it here.
</dl>

## Aliases:
<ul>
<li>say()
</ul>

## Example:
  `GHI_Say(""Hello Azeroth!"",3);`
This script should cause you to say ""Hello Azeroth!"" after a 3 second wait.