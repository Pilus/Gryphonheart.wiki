## Syntax:

GHI_ApplyBuff(name, text, texture, untilCancelled, filter, debuffType, duration, cancelable, stackable, count, delay, range, alwaysCastOnSelf)

## Arguments:
<dl>
<dt>name 
<dd>''(String)''
<dd> This is the name of the buff.
<dt>text
<dd>''String''
<dd> This is the buff's description.
<dt>texture
<dd>''String''
<dd> This is the texture path to the icon for the buff. Remember to use double slashes.
<dt>untilCancelled
<dd>''Boolean''
<dd>Mark this true if the buff persists until canceled.
<dt>filter
<dd>''String''
<dd> Choose Helpful if a buff or Harmful if a debuff.
<dt>debuffType 
<dd>''String''
<dd> Choose from this list of Buff Types:  Curse, Disease, Magic, Poison, Physical
<dt>duration
<dd>''Number''
<dd>The duration time of the buff in seconds.
<dt>cancelable
<dd>''Boolean''
<dd>mark true if the player can cancel a helpful buff by right clicking.
<dt>stackable 
<dd>''(Boolean)''
<dd> True or False if the buff can have multiple stacks
<dt>count 
<dd>''(Number)''
<dd> This is the amount of stacks of the buff to apply
<dt>delay
<dd>''Number''
<dd> The delay to wait before the buff is cast.
<dt>range
<dd>''Number''
<dd> The range in meters / yards. Used for area buffs.
<dt>alwaysCastOnSelf
<dd>''Boolean''
<dd>Mark true if yo want to make sure the buff does not cast on anyone but the user.
</dl>

## Aliases:
<ul>
  <li>ApplyBuff()
  <li>ApplyGHIBuff()
</ul>
## Example:

  `local buffName = ""Awesome!""`

  `local buffText = ""You are imbued with the power of pure awesomeness. Rock on man!""`

  `local buffIcon = ""Interface\\ICONS\\Ability_Mage_FieryPayback""`

  `GHI_ApplyBuff(buffName, buffText, buffIcon, true, ""Helpful"", ""Magic"", 0, true, false, 1, 0, 0,1)` 

This script creates a buff of ""Awesome!"" on the player.