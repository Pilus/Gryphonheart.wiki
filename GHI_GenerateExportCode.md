## Syntax:

GHI GenerateExportCode(itemGuid, amount, scriptBefore, req, scriptAfter, containerGuid, containerSlot) 

## Arguments:

GHI GenerateExportCode(itemGuid, amount, scriptBefore, req, scriptAfter, containerGuid, containerSlot)   has 7 arguments.

<dl>
<dt>itemGuid
<dd>''String''
<dd>The GUID of the item you wish to count.
</dl>

<dl>
<dt>amount
<dd>''number''
<dd>the amount to produce on import (such as a stack of 5)
</dl>

<dl>
<dt>scriptBefore
<dd>''string''
<dd>script to do before import, handling requirement
</dl>

<dl>
<dt>req
<dd>''string''
<dd>if the import should have limitations/requirements
</dl>

<dl>
<dt>scriptAfter
<dd>''number''
<dd>a script to do after import
</dl>

<dl>
<dt>containerGUID (optional)
<dd>''string''
<dd>container guid to import to, main ghi bag defualt.
</dl>

<dl>
<dt>containerSlot (optional)
<dd>''string''
<dd>container slot to import to, main ghi bag defualt.
</dl>

## Returns:
<dl>
<dt>exportCode
<dd>''string''
<dd>the export code for the item
</dl>

## Example:
> `local scriptBefore = "IMPORT_REQ = true;";`

> `		local req = "IMPORT_REQ == true";`

> `		local scriptAfter = "";`

> ``

> `--change the creator to importing user`

> `scriptAfter = scriptAfter .. " G_Import.item.creater = UnitName(\"player\");"`

> ``

> `-- also change ID`

> `scriptAfter = scriptAfter .. " G_Import.ID = GHI_GUID().MakeGUID();"`

> ``

> `GHI_GenerateExportCode("12346xc0", 1, scriptBefore, req, scriptAfter)`

> `