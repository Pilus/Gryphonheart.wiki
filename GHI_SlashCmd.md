## Syntax
 obj = GHI_SlashCmd(mainSlashPrefix)
 obj.function()
## Arguments
<dl><dt>mainSlashPrefix
<dd>''String''
<dd>The string for the slash command you wish to enter. (Example: "Boss" for /Boss)
</dl>
## Functions
### SetDefaultFunc(func)
#### Arguments
<dl><dt>func
<dd>''Function''
<dd>This is the function to do when the slash command is entered.
</dl>


### RegisterSubPrefix(subPrefix, func)
#### Arguments
<dl><dt>subPrefix
<dd>''String''
<dd>This is the argument to the slash command, (Example: "Fight" for /Boss Fight)
<dt>func
<dd>''Function''
<dd>This is the function to do when the slash command with argument is entered.
</dl>

## Example
> `local mainFunc = function()`

> `  print("Like A Boss!")`

> `end`

> `local subFunc = function()`

> `  local bossMan = GetUnitName("player")`

> `  print(bossMan.." slashes commands like a Boss.")`

> `end`

> `local likeA = GHI_SlashCmd("boss")`

> `likeA.SetDefaultFunc(mainFunc)`

> `likeA.RegisterSubPrefix("man", subFunc)`