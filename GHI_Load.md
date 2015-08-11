## Syntax:

GHI_Load(index)

## Arguments:
GHI_Load() has one required argument. This API call requires a variable saved by [[GHI_Save()]]
<dl>
<dt>index
<dd>''String''
<dd>This string is the name of a variable you saved previously with [[GHI_Save()]]. This variable is saved even after log out. So be very careful what you name your variables.
</dl>


## Returns:
<dl>
<dt>var
<dd>''Any''
<dd>Returns the data stored in the variable passed with "index".
</dl>


## Example:
> `local strRate = GHI_Load("str")`

> `print("Strength: "..strRate)`

This script loads the variable strRate and then prints a sentence containing it.