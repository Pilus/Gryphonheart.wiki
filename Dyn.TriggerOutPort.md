## Syntax:

dyn.TriggerOutPort(portGuid)

## Arguments:

dyn.TriggerOutPort() has 1 required argument.

<dl>
<dt>portGuid
<dd>''String''
<dd>The port to trigger. In a script node, these are either "portA" or "portB".
</dl>

## Example:
>  `if UnitSex("player") == 1 then`

>  `    dyn.TriggerOutPort("portA")`

>  `else`

>  `    dyn.TriggerOutPort("portB")`

>  `end`

This function call is used in an advanced item script node to trigger one of the out ports on the node. The script here triggers a port based on the results of the player's sex.