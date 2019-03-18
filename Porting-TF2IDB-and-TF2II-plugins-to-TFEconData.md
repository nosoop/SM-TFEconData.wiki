This entry is up-to-date as of ***version 0.5.1*** of the plugin.  Newer versions may have added natives that I forgot to add here.

These are the closest available equivalents for both TF2II and TF2IDB.  The following terminology is used:

* "maps directly" indicates the function name can be replaced and everything should work as expected provided there are no additional conditions that need to be met (listed in the same bullet point)
* "can be done" indicates that a similar native exists, so you should be able to get the same functionality with some rewriting
* "has no equivalent" indicates that TF2 Econ Data isn't capable of that functionality (yet!)
* "requires memory access" indicates that TF2 Econ Data doesn't have a specific native for that functionality (yet?), but you can read the information with `LoadFromAddress()` and `TF2Econ_GetItemDefinitionAddress()` if you really need the information right now

## TF2ItemsInfo to TFEconData

* `TF2II_IsItemSchemaPrecached()` maps directly to `true`
* `TF2II_IsValidItemID()` maps directly to `TF2Econ_IsValidDefinitionIndex()`
* `TF2II_GetItemName()` maps directly to `TF2Econ_GetItemName()`
* `TF2II_ItemHasProperty()` can be done with calls to `TF2Econ_GetItemDefinitionString()`
* `TF2II_GetItemClass()` maps directly to `TF2Econ_GetItemClassName()`
* `TF2II_GetItemSlot()` maps directly to `TF2Econ_GetItemSlot()`, with the restrictions that the player class must be specified (I don't believe `TFClass_Unknown` returns the default class), and `-1` is the return value for invalid class / slot combinations
* `TF2II_GetItemSlotName()` can be done with `TF2Econ_GetItemDefinitionString(int defindex, "item_slot", ...)` (I think)
* `TF2II_GetListedItemSlot()` has no equivalent (not sure what the difference is between this and `TF2II_GetItemSlot()`)
* `TF2II_GetListedItemSlotName` has no equivalent
* `TF2II_IsItemUsedByClass()` can be done by checking if `TF2Econ_GetItemSlot()` returns -1 for the given player class.
* `TF2II_GetItemMinLevel()` and `TF2II_GetItemMaxLevel()` can be done by passing in integer variables by-ref to `TF2Econ_GetItemLevelRange()`
* `TF2II_GetItemQuality()` has no equivalent
* `TF2II_GetItemQualityName()` has no equivalent
* `TF2II_GetItemNumAttributes()` has no equivalent, but it can be done with [TF2Attributes][] via `TF2Attrib_GetStaticAttribs()`
* `TF2II_GetItemAttributeName()` has no equivalent
* `TF2II_GetItemAttributeID()` has no equivalent, but it can be done with [TF2Attributes][] via `TF2Attrib_GetStaticAttribs()`
* `TF2II_GetItemAttributeValue()` has no equivalent, but if you have the attribute name you can use `TF2Econ_GetItemDefinitionString(defindex, "static_attrs/${attr}", ...)` to get the value; otherwise, it can be done with [TF2Attributes][] via `TF2Attrib_GetStaticAttribs()`
* `TF2II_GetItemAttributes()` has no equivalent, but it can be done with [TF2Attributes][] via `TF2Attrib_GetStaticAttribs()`
* `TF2II_GetToolType()` can be done with `TF2Econ_GetItemDefinitionString(defindex, "tool/type", ...)`
* `TF2II_ItemHolidayRestriction()` can be done with `TF2Econ_GetItemDefinitionString(defindex, "holiday_restriction", ...)` and checking the string for your holiday
* `TF2II_GetItemEquipRegions()` has no equivalent
* `TF2II_IsValidAttribID()` has no equivalent
* `TF2II_GetAttribName()` has no equivalent
* `TF2II_GetAttribClass()` has no equivalent
* `TF2II_GetAttribDispName()` has no equivalent
* `TF2II_GetAttribMinValue()` has no equivalent
* `TF2II_GetAttribMaxValue()` has no equivalent
* `TF2II_GetAttribGroup()` has no equivalent
* `TF2II_GetAttribDescrString()` has no equivalent
* `TF2II_GetAttribDescrFormat()` has no equivalent
* `TF2II_HiddenAttrib()` has no equivalent
* `TF2II_GetAttribEffectType()` has no equivalent
* `TF2II_AttribStoredAsInteger()` has no equivalent
* `TF2II_GetItemKeyValues()` has no equivalent, but if you know the key(s) you're looking for you can use `TF2Econ_GetItemDefinitionString()`
* `TF2II_GetItemKey()` can be done by running `StringToInt` on the output of `TF2Econ_GetItemDefinitionString()`
* `TF2II_GetItemKeyFloat()` can be done by running `StringToFloat` on the output of `TF2Econ_GetItemDefinitionString()`
* `TF2II_GetItemKeyString()` maps directly to `TF2Econ_GetItemDefinitionString()` (with an optional default value as an additional argument)
* `TF2II_GetAttribKeyValues()` has no equivalent
* `TF2II_GetAttribKey()` has no equivalent
* `TF2II_GetAttribKeyFloat()` has no equivalent
* `TF2II_GetAttribKeyString()` has no equivalent
* `TF2II_IsConflictRegions()` has no equivalent
* `TF2II_GetQualityByName()` has no equivalent
* `TF2II_GetQualityName()` has no equivalent
* `TF2II_GetAttributeIDByName()` has no equivalent
* `TF2II_GetAttributeNameByID()` has no equivalent
* `TF2II_FindItems()` can be done with `TF2Econ_GetItemList()`
* `TF2II_ListAttachableEffects()` has no equivalent
* `TF2II_ListEffects()` has no equivalent
* `TF2II_ListAttachableEffects()` has no equivalent
* `TF2II_GetItemLevelByID()` can be done by calling `GetRandomInt` after getting the level range with `TF2Econ_GetItemLevelRange()`
* `TF2II_GetQualityColor()` has no equivalent
* `TF2II_GetSlotByName()` has no equivalent


## TF2IDB to TFEconData

* `TF2IDB_IsValidItemID()` maps directly to `TF2Econ_IsValidDefinitionIndex()`
* `TF2IDB_GetItemName()` maps directly to `TF2Econ_GetItemName()`
* `TF2IDB_GetItemClass()` maps directly to `TF2Econ_GetItemClassName()`
* `TF2IDB_GetItemSlotName()` has no equivalent
* `TF2IDB_GetItemSlot()` maps directly to `TF2Econ_GetItemSlot()`, with the restrictions that the player class must be specified (I don't believe `TFClass_Unknown` returns the default class), and `-1` is the return value for invalid class / slot combinations
* `TF2IDB_GetItemQualityName()` has no equivalent
* `TF2IDB_GetItemQuality()` requires memory access
* `TF2IDB_GetItemLevels()` maps directly to `TF2Econ_GetItemLevelRange()`
* `TF2IDB_GetItemAttributes()` has no equivalent
* `TF2IDB_GetItemEquipRegions()` has no equivalent
* `TF2IDB_DoRegionsConflict()` has no equivalent
* `TF2IDB_ListParticles()` has no equivalent
* `TF2IDB_FindItemCustom()` can be done with `TF2Econ_GetItemList()` for items; instead of writing an SQL query you pass in a filter function and use the other available natives to restrict your selection
* `TF2IDB_ItemHasAttribute()` has no equivalent, but if you have the attribute name you can use `TF2Econ_GetItemDefinitionString(defindex, "static_attrs/${attr}", ...)` to see if the attribute exists, or it can be done with [TF2Attributes][] via `TF2Attrib_GetStaticAttribs()`
* `TF2IDB_UsedByClasses()` can be done by iterating over `TFClassType` and checking the result of `TF2Econ_GetItemSlot()`
* `TF2IDB_IsValidAttributeID()` has no equivalent
* `TF2IDB_GetAttributeName()` has no equivalent
* `TF2IDB_GetAttributeClass()` has no equivalent
* `TF2IDB_GetAttributeType()` has no equivalent
* `TF2IDB_GetAttributeDescString()` has no equivalent
* `TF2IDB_GetAttributeDescFormat()` has no equivalent
* `TF2IDB_GetAttributeEffectType()` has no equivalent
* `TF2IDB_GetAttributeArmoryDesc()` has no equivalent
* `TF2IDB_GetAttributeItemTag()` has no equivalent
* `TF2IDB_GetAttributeProperties()` has no equivalent
* `TF2IDB_GetQualityName()` has no equivalent
* `TF2IDB_GetQualityByName()` has no equivalent
* `TF2IDB_CustomQuery()` has no equivalent

[TF2Attributes]: https://github.com/FlaminSarge/tf2attributes