## Syntax:

GHI_DoScript(code[,delay])

## Arguments:

GHI_ has 1 required argument and 1 optional argument.

<dl>
<dt>code
<dd>''string''
<dd>This is a string of code to be executed. It is recommended that you place it in double brackets instead of quotes. `( [[ code ]])`
<dt>delay [optional]
<dd>''number''
<dd>The delay in seconds you wish to delay the script from executing
</dl>

## Aliases:
<ul>
<li>DoScript()
</ul>

## Example:
> `local code = [[print("I'm some code")]]`

> `GHI_DoScript(code, 5)`

This will execute the code stored in the variable "code" after a 5 second delay.