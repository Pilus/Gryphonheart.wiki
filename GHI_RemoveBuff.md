## Syntax:

GHI_RemoveBuff(name, filter, count, delay)

## Arguments:

GHI_RemoveBuff has 2 required arguments and 2 optional arguments.

<dl>
<dt>name
<dd>''(String)''
<dd>This is the name of the buff to remove.
<dt>filter
<dd>''(String)''
<dd>This is the type of buff you are removing, either Helpful or Harmful.
<dt>count [optional]
<dd>''(Number)''
<dd>This is how many stacks of the buff you wish to remove.
<dt>delay [optional]
<dd>''(Number)''
<dd>This is the time you wish to delay the buff removal by counted in seconds.
</dl>

## Aliases:
<ul>
  <li>RemoveGHIBuff()
</ul>

## Example:
>  `GHI_RemoveBuff("Hallucinogenic Poison","Harmful",2,5)`

This script removes two stacks of Hallucinogenic Poison debuff after 5 seconds have passed.