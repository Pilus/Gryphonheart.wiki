## Syntax
 obj = GHI_Comm()
 obj.function()

## Functions
### AddRecieveFunc(prefix, rcvFunc)
#### Arguments
<dl><dt>prefix
<dd>''String''
<dd>This is a string used to identify a command sent for processing by a function.
<dt>rcvFunc
<dd>''Function''
<dd> When the prefix is received it will execute this function.
</dl>
'''Note:'''
This function can process arguments passed with GHI_Comm().Send() The arguments are passed in order to the rcvFunc.


### Send(prio, target, prefix, ...)
#### Arguments
<dl>
<dt>prio
<dd>''String''
<dd>This is a string that states the priority of the message. Normally it should be set to "NORMAL".
<dt>target
<dd>''String''
<dd>This is the intended recipient of the addon message.
<dt>prefix
<dd>''String''
<dd>This is the prefix string being sent to trigger a function.
<dt> ...
<dd>''Any''
<dd>These are additional arguments to be passed when sending.
</dl>
## Example
> `local pingComm = GHI_Comm()`

> `local pinger = function(name)`

> `  print(name.." pinged you.")`

> `end`

> `pingComm.AddRecieveFunc("PING",pinger)`



> `local pingComm = GHI_Comm()`

> `local name = UnitName("player")`

> `local targ = UnitName("target")`

> `pingComm.Send("NORMAL", targ , "PING", name)`

This script acts as a sender and receiver for pinging a target. You can test it on yourself by targeting yourself and using the item.