## Syntax:

GHI_Pronoun(tense, upper, tar)

## Arguments:

GHI_ has 1 required argument and 2 optional arguments.

<dl>
<dt>tense
<dd>''string''
<dd>This is the tense or form of the pronoun. Nominative or Posessive (nom, pos)
<table border="1" cellpadding="3">
<tr align="center"><td>'''Nominative'''</td><td>'''Posessive'''</td></tr>
<tr><td>it</td><td>its</td></tr>
<tr><td>he</td><td>his</td></tr>
<tr><td>she</td><td>her</td></tr>
</table>
<dt>upper [optional]
<dd>''boolean''
<dd>If true, the first letter of the pronoun will be capitalized.
<dt>tar [optional]
<dd>''boolean''
<dd>If true it will use the player's target's gender instead of the player's.
</dl>

## Notes:
This function is not currently localized.

## Example:
> `GHI_Emote("presses a few buttons on "..GHI_Pronoun("pos").." %L")`

This script will do the emote but substitute the correct possessive pronoun for the user.