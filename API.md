GHI v.2.0 includes a lot of changes in the GHI releated API available to the item scripts.

The following functions is available:

## Contents
1. [[Actions|API#actions]]
2. [[Texture Animation|API#texture-animation]]
3. [[Misc|API#misc]]
4. [[Classes|API#classes]]
5. [[Game World Data|API#game-world-data]]
6. [[Container|API#container]]
7. [[Stack|API#stack]]
8. [[Dynamic action|API#dynamic action]]
9. [[Modify Item|API#modify-item]]
10. [[API Example|API#api-example]]

## Actions
Action api rev 991

* [[GHI_Emote]](text, delay, target[, evtManualItemGuid])
* [[GHI_Say]](text, delay[, evtManualItemGuid])
* [[GHI_ApplyBuff]](name, text, texture, untilCancelled, filter, debuffType, duration, cancelable, stackable, count, delay, range, alwaysCastOnSelf)
* [[GHI_CountBuffs]](name, unit)
* [[GHI_RemoveBuff]](name, filter, count, delay)
* [[GHI_RemoveAllBuffs]]()
* [[GHI_PlaySound]](path, delay)
* [[GHI_PlayAreaSound]](path, range, delay)
* [[GHI_SendChatMessage]](text, chatType, language, channel, delay[, evtManualItemGuid])
* [[GHI_ShowBook]](itemContainerGuid, itemContainerSlot, title, pages, material, font, normalSize, h1Size, h2Size)
* [[GHI_ProduceItem]](guid, amount[, containerGuid])
* [[GHI_ConsumeItem]](guid, amount)
* [[GHI_OpenBag]](itemContainerGuid, itemContainerSlot, size, texture)
* [[GHI_ScreenFlash]](fadeIn, fadeOut, duration, color [, alpha, texture, blend, repeating]) [Some arguments will be implimented in 2.0.12]
* [[GHI_ScreenShake]](duration , intensity)[Implimented in 2.0.10]
* [[IsRequirementFullfilled]](rType,rDetail,exeFunc)

## Texture Animation
* [[GHI_AnimHoverTexture]](texture, effectDuration, startingColor, endingColor)
* [[GHI_AnimBuffCastTexture]](texture, effectDuration, startingColor, endingColor)
* [[GHI_AnimShield]](texture, effectDuration, startingColor, endingColor)

## Misc
Misc api rev 932
* [[GHI_GetTimeString]](sec)
* [[GHI_GetPreciseTimeString]](sec)
* [[GHI_GenerateLink]](guid)
* [[GHI_Message]](msg)
* [[GHI_ColorString]](str, r, g, b)
* [[GHI_SetSelectItemCursor]](clickFunction, clearFunction, identifier)
* [[GHI_GetCurrentCursor]]()
* [[GHI_SetCursor]](cursorType, cursorDetail, onClearFunc, onOverlayClickFunc, ...)
* [[GHI_ClearCursor]]()
* [[strsubutf8]](str, a, b)
* [[strfindutf8]](str, ptrn)
* [[GHI_GetColors]]()
* [[GHI_Save]](index,var)
* [[GHI_Load]](index)
* [[GHI_DoScript]](code[,delay]) -- aka DoScript
* [[GHI_Pronoun]](tense, upper, tar)
* [[GHI_SetKeyBinding]](key,func)

## Classes
Classes api of rev 932 The following is class objects. See the page for each object for the api of the returned object.

* [[GHI_Timer]](func, interval, onceOnly)
* [[GHI_Comm]]()
* [[GHI_ChannelComm]]()
* [[GHI_Event]](event,func)
* [[GHI_Position]]()
* [[GHI_SlashCmd]]()

## Game World Data
Game world data api of rev 933

* [[GHI_GetZoneLevel]](zoneName)
* [[GHI_GetCurrentZoneLevel]]()
* [[GHI_GetZoneClimate]](zoneName)
* [[GHI_GetCurrentZoneClimate]]()
* [[GHI_GetCurrentTemperature]]()

## Container
Container api of rev 990

* [[GHI_CanCopyItem]](itemGuid)
* [[GHI_CopyContainerItem]](containerGuid, containerSlot, amount)
* [[GHI_CountItem]](itemGuid)
* [[GHI_DisplayAttributeAndInstanceInfo]](containerGuid, containerSlot)
* [[GHI_DisplayContainerItemTooltip]](containerGuid, containerSlot, tooltipFrame, anchorFrame, showInspectionDetails)
* [[GHI_DisplayItemTooltip]](itemGuid, tooltipFrame)
* [[GHI_FindOneItem]](itemGuid)
* [[GHI_GenerateExportCode]](itemGuid, amount, scriptBefore, req, scriptAfter, containerGuid, containerSlot)
* [[GHI_GetContainerInfo]](containerGuid)
* [[GHI_GetItemCooldown]](itemGuid)
* [[GHI_GetItemInfo]](itemGuid)
* [[GHI_ImportItemFromCode]](code)
* [[GHI_IsBeingEdited]](itemGuid)
* [[GHI_PickupContainerItem]](containerGuid, containerSlot)
* [[GHI_SplitContainerItem]](containerGuid, containerSlot, amount)
* [[GHI_UseItem]](bag,slot)

## Stack
Stack api of rev 990

The stack API gives information about the current executing item.
* [[stack.ChangeInstanceAmount]](amount)
* [[stack.GetAmount]]()
* [[stack.GetAttribute]](attributeName, itemInstanceIndex)
* [[stack.GetContainerGuid]]()
* [[stack.GetContainerSlot]]()
* [[stack.GetInstanceAmount]]([number])
* [[stack.GetInstanceCount]]()
* [[stack.GetItemGuid]]()
* [[stack.GetPosition]]()
* [[stack.SetAttribute]](attributeName, value, itemInstanceIndex)
* [[stack.SetInstanceAmount]](amount[, number])

## Dynamic action
Dynamic action api of rev 990

The dyn functions are only available to scripts executing inside a dynamic action.
* [[dyn.GetCurrentPort]]()
* [[dyn.GetInput]](inputGuid)
* [[dyn.SetOutput]](outputGuid,value)
* [[dyn.SetPortInFunction]](portGuid,func)
* [[dyn.TriggerOutPort]](portGuid)

## Modify Item
Modify item api of rev 1005

Modify Item API is used for Creation and Editing of an item within a script. [[GHI_CreateItem|Modify_Item]] and [[GHI_EditItem|Modify_Item]] both returns an item object.

There are a number of functions for these two objects. There are two basic kinds of these: Item Info and Item Modification.

which got the following functions:

[[Modify Item API: Item Info]]
* .DisplayItemTooltip
* .GetAuthorInfo
* .GetCooldown
* .GetFlavorText
* .GetGUID
* .GetItemComplexity
* .GetItemInfo
* .GetLastCastTime
* .GetSimpleAction
* .GetSimpleActionCount
* .GetVersions
* .IsConsumed
* .IsCopyable
* .IsEditable
* .IsOnCooldown

[[Modify Item API: Edit Item]]

* .AddSimpleAction
* .IncreaseVersion
* .RemoveSimpleAction
* .Save
* .SetComment
* .SetConsumed
* .SetCooldown
* .SetCopyable
* .SetEditable
* .SetIcon
* .SetLastCastTime
* .SetName
* .SetQuality
* .SetStackSize
* .SetUseText
* .SetWhite1
* .SetWhite2

## API Example
Here we will list more complicated API examples with extensive commenting for you to learn from and use.

* Gnomish Raffle Machine
In order to demonstrate many functions of the API and to assist in an event on the Earthen Ring server, we present this [[Gnomish Raffle Machine]] for you to learn from.