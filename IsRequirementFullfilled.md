## Syntax:

IsRequirementFullfilled(rType,rDetail,exeFunc)

## Arguments:

IsRequirementFullfilled() has 3 required arguments.

<dl>
<dt>rType
<dd>''String''
<dd>This is the requirement you are checking for. Any numbers should be given without quotes.
      <table cellpadding="8" cellspacing="0" border="1">
        <tr valign="top">
            <td bgcolor="#666666" align="center">'''Type'''</td>
            <td bgcolor="#CCCCCC" align="center">'''Detail'''</td>
            <td bgcolor="#666666" align="center">'''Type'''</td>
            <td bgcolor="#CCCCCC" align="center">'''Detail'''</td>
        <tr valign="top">
            <td bgcolor="#CCCCCC">Name</td>
            <td> Character's Name</td>
            <td bgcolor="#CCCCCC"> Base Stats</td>
            <td>
               <ul>
                   <li>Strength OR Str
                   <li>Agility OR Agi
                   <li>Stamina OR Sta
                   <li>Intellect OR Int
                   <li>Spirit OR Spi
                   <li>Armor OR Arm
               </ul>
            </td>
            </tr>
         <tr valign="top">
            <td bgcolor="#CCCCCC">Level</td>
            <td>Level as a Number</td>
            <td bgcolor="#CCCCCC">Reputation</td>
            <td></td>
        </tr>
         <tr valign="top">
            <td bgcolor="#CCCCCC">Zone</td>
            <td>Zone Name</td>
            <td bgcolor="#CCCCCC">Honor Kills</td>
            <td>Number of Honorable Kills</td>
         </tr>
         <tr valign="top">
            <td bgcolor="#CCCCCC">SubZone</td>
            <td>Sub Zone Name</td>
            <td bgcolor="#CCCCCC">Normal Buff</td>
            <td>Normal Buff Name</td>
         </tr>
         <tr valign="top">
            <td bgcolor="#CCCCCC">Guild</td>
            <td>Guild Name</td>
            <td bgcolor="#CCCCCC">GHI Buff</td>
            <td>GHI Buff Name</td>
         </tr>
         <tr valign="top">
            <td bgcolor="#CCCCCC">Class</td>
            <td>Player Class</td>
            <td bgcolor="#CCCCCC">LUA Statement</td>
            <td>A snippet of lua code</td>
         </tr>
         <tr valign="top">
            <td bgcolor="#CCCCCC">Race</td>
            <td> Player Race</td>
            <td bgcolor="#CCCCCC">Normal Item</td>
            <td>Name of a Real Item, exactly as displays in ToolTip</td>
        </tr>
        <tr valign="top">
            <td bgcolor="#CCCCCC">Gender</td>
            <td>
               <ul>
                   <li>Male OR M
                   <li>Female OR F
                   <li>None OR N
               </ul>
            </td>
            <td bgcolor="#CCCCCC"></td>
            <td></td>
         </tr>
      </table>
<dt>rDetail
<dd>''String''
<dd>A String containing the data specifics to look for. See Previous Table
<dt>exeFunc
<dd>''Function''
<dd>A Function to activate if the requirement is met.
</dl>

## Aliases:
None

## Example:
> `local printSuccess = function() print("Sucess.") end`

> `IsRequirementFullfilled("Gender","Male",printSuccess())`

This script will print "Success." in your chat log if you are a male.