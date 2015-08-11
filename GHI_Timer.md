## Syntax:

GHI_Timer(func, interval, onceOnly)

## Arguments:

GHI_Timer has 2 required arguments and 1 optional argument.

<dl>

<dt>func
<dd>''Function''
<dd>Define a function as a variable and pass it to GHI_Timer to have it executed at predetermined intervals. The function must be define, even if it is a standard function.

<dt>interval
<dd>''Number''
<dd>This is the time between executions of the function listed in seconds.

<dt>onceOnly  [optional]
<dd>''Boolean''
<dd>If marked true, the function will trigger only once after the interval has passed. If marked false or left off the function will repeat until the UI is reloaded.

</dl>

## Example:
> `local func = function()  GHI_ScreenFlash(1, 1, 2,"teal")  end`

> `local interval = 2`

> `GHI_Timer(func,interval)`

This script will cause the screen to continuously flash teal.