# LibQTip-2.0

## AcquireTooltip


```lua
(method) LibQTip-2.0:AcquireTooltip(key: string, numColumns?: number, ...JustifyH)
  -> LibQTip-2.0.Tooltip
```

 Create or retrieve the Tooltip with the given key.

 If additional arguments are passed, they are passed to :SetColumnLayout for the acquired Tooltip.

@*param* `key` — The Tooltip key. A key unique to this Tooltip should be provided to avoid conflicts.

@*param* `numColumns` — Minimum number of Columns

@*param* `...` — Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

 ***
 Example Tooltip with 5 Columns justified as left, center, left, left, left:
 ``` lua
 local tooltip = LibStub('LibQTip-2.0'):Acquire('MyFooBarTooltip', 5, "LEFT", "CENTER")
 ```
 ***

```lua
...(param):
    | "LEFT"
    | "RIGHT"
    | "CENTER"
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## CallbackRegistry


```lua
LibQTip-2.0.CallbackRegistry
```

CallbackHandler-1.0 interface.

## CellMetatable


```lua
table<"__index", LibQTip-2.0.Cell>
```

The base metatable for all Cells.

## CellPrototype


```lua
LibQTip-2.0.Cell
```

The prototype all Cells are derived from.

## CellProviderKeys


```lua
string[]
```

List of registered CellProviders, sorted alphabetically.

## CellProviderMetatable


```lua
table<"__index", LibQTip-2.0.CellProvider>
```

The base metatable for all CellProviders.

## CellProviderPairs


```lua
(method) LibQTip-2.0:CellProviderPairs()
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. table<string, LibQTip-2.0.CellProvider|nil>
```

 Return an iterator on the registered CellProviders.

## CellProviderPrototype


```lua
LibQTip-2.0.CellProvider
```

The prototype all CellProviders are derived from.

## CellProviderRegistry


```lua
table<string, LibQTip-2.0.CellProvider|nil>
```

Registered CellProviders.

## CreateCellProvider


```lua
(method) LibQTip-2.0:CreateCellProvider(templateCellProvider?: LibQTip-2.0.CellProvider)
  -> values: CreateCellProviderValues
```

 Creates a new CellProvider, using an existing CellProvider or the LibQTip-2.0 default CellProvider as a template.

@*param* `templateCellProvider` — An existing CellProvider used as a template for the new CellProvider.

@*return* `values` — The new CellProvider, new Cell prototype, and base Cell prototype.

## DefaultCellPrototype


```lua
LibQTip-2.0.Cell
```

The library default Cell interface.

## DefaultCellProvider


```lua
LibQTip-2.0.CellProvider
```

The library default CellProvider interface.

## FrameMetatable


```lua
table<"__index", Frame>
```

Used for default Frame methods.

## GetCellProvider


```lua
(method) LibQTip-2.0:GetCellProvider(key: string)
  -> LibQTip-2.0.CellProvider|nil
```

 Retrieves a registered CellProvider using the provided key.

@*param* `key` — The CellProvider key.

## GetCellProviderKeys


```lua
(method) LibQTip-2.0:GetCellProviderKeys()
  -> LibQTip-2.0.CellProvider[]
```

 Returns an alphabetically-sorted list of all registered CellProvider keys.

## IsAcquired


```lua
(method) LibQTip-2.0:IsAcquired(key: string)
  -> boolean
```

 Check if a Tooltip has been acquired with the specified key.

@*param* `key` — The Tooltip key.

## RegisterCallback


```lua
fun(target: table, eventName: LibQTip-2.0.EventName, handler: string|fun(eventName: LibQTip-2.0.EventName, ...unknown))
```

CallbackHandler-1.0 interface.

## RegisterCellProvider


```lua
(method) LibQTip-2.0:RegisterCellProvider(key: string, cellProvider: LibQTip-2.0.CellProvider)
  -> isSuccess: boolean
```

 Registers a CellProvider using the provided key. Registration fails if the key has already been used.

@*param* `key` — The CellProvider key.

@*param* `cellProvider` — The CellProvider to register.

@*return* `isSuccess` — Whether or not the CellProvider was successfully registered.

## ReleaseTooltip


```lua
(method) LibQTip-2.0:ReleaseTooltip(tooltip: LibQTip-2.0.Tooltip)
```

 Return an acquired Tooltip to the heap. The Tooltip is cleared and hidden.

@*param* `tooltip` — The Tooltip to release. Any invalid values are silently ignored.

## ScriptManager


```lua
LibQTip-2.0.ScriptManager
```

Manages all library Script interactions.

## TooltipManager


```lua
LibQTip-2.0.TooltipManager
```

Manages all library Tooltip interactions.

## TooltipPairs


```lua
(method) LibQTip-2.0:TooltipPairs()
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. table<string, LibQTip-2.0.Tooltip|nil>
```

 Return an iterator on the acquired Tooltips.

## UnregisterCallback


```lua
fun(target: table, eventName: LibQTip-2.0.EventName)
```

CallbackHandler-1.0 interface.

## Version


```lua
table
```


---

# LibQTip-2.0.CallbackRegistry

## Fire


```lua
fun(self: LibQTip-2.0.CallbackRegistry, eventName: LibQTip-2.0.EventName, ...unknown)
```


---

# LibQTip-2.0.Cell

## CellProvider


```lua
LibQTip-2.0.CellProvider
```

The CellProvider responsible for Cells of this type.

## ColSpan


```lua
integer
```

The number of columns the cell will span. Defaults to 1.

## ColumnIndex


```lua
integer
```

The Column index of Cell.

## FontString


```lua
FontString
```

The FontString used to set and display textual values on the Cell.

## GetContentHeight


```lua
(method) LibQTip-2.0.Cell:GetContentHeight()
  -> height: number
```

 Returns the height of the Cell's FontString.

## GetPosition


```lua
(method) LibQTip-2.0.Cell:GetPosition()
  -> rowIndex: number
  2. columnIndex: number
```

 Returns the Cell's position within the containing Tooltip.

@*return* `rowIndex` — The Row index of Cell.

@*return* `columnIndex` — The Column index of Cell.

## GetSize


```lua
(method) LibQTip-2.0.Cell:GetSize()
  -> width: number
  2. height: number
```

 Returns the size of the Cell.

@*return* `width` — The width of the Cell.

@*return* `height` — The height of the Cell.

## GetText


```lua
(method) LibQTip-2.0.Cell:GetText()
  -> string
```

 Returns the text of the Cell.

## GetTextColor


```lua
(method) LibQTip-2.0.Cell:GetTextColor()
  -> r: number
  2. g: number
  3. b: number
  4. a: number
```

 Returns the text color of the Cell.

@*return* `r` — Red color value of the Cell's text.

@*return* `g` — Green color value of the Cell's text.

@*return* `b` — Blue color value of the Cell's text.

@*return* `a` — Alpha level of the Cell's text.

## HorizontalJustification


```lua
JustifyH
```

Cell-specific justification to use ("CENTER", "LEFT" or "RIGHT"). Defaults to the justification of the Column where the Cell resides.

## LeftPadding


```lua
integer
```

Pixel padding on the left side of the Cell's value. Defaults to 0.

## MaxWidth


```lua
integer
```

The maximum width (in pixels) of the Cell. If the Cell's value is textual and exceeds this width, it will wrap to a new line. Must not be less than the value of MinWidth.

## MinWidth


```lua
integer
```

The minimum width (in pixels) of the Cell. Must not exceed the value of MaxWidth.

## OnContentChanged


```lua
(method) LibQTip-2.0.Cell:OnContentChanged()
```

 Invoked when the Cell's content changes.

## OnCreation


```lua
(method) LibQTip-2.0.Cell:OnCreation()
```

 This method is called on newly created Cells for initialization.

## OnRelease


```lua
(method) LibQTip-2.0.Cell:OnRelease()
```

 Invoked when the Cell is released back to its CellProvider.

## RightPadding


```lua
integer
```

Pixel padding on the right side of the Cell's value. Defaults to 0.

## RowIndex


```lua
integer
```

The Row index of Cell.

## SetColSpan


```lua
(method) LibQTip-2.0.Cell:SetColSpan(size: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the number of Columns the Cell will span. Defaults to 1.

@*param* `size` — The number of Columns the Cell will span. Providing a negative or zero size will count back from the rightmost Column and update the ColSpan to its effective value.

## SetColor


```lua
(method) LibQTip-2.0.Cell:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the background color for the Cell.

@*param* `r` — Red color value of the Cell. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the Cell. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the Cell. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the Cell. Defaults to 1.

## SetFont


```lua
(method) LibQTip-2.0.Cell:SetFont(font?: Font|FontObject)
  -> cell: LibQTip-2.0.Cell
```

 Sets FontObject for the Cell's FontString.

@*param* `font` — The rendering Font. Defaults to the Tooltip's DefaultFont or DefaultHeadingFont, depending on the Cell's designation.

```lua
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
font:
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
```

## SetJustifyH


```lua
(method) LibQTip-2.0.Cell:SetJustifyH(horizontalJustification: JustifyH)
  -> cell: LibQTip-2.0.Cell
```

 Sets the horizontal justification of the Cell's FontString.

@*param* `horizontalJustification` — Cell-specific justification to use.

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## SetLeftPadding


```lua
(method) LibQTip-2.0.Cell:SetLeftPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the left pixel padding of the Cell.

## SetMaxWidth


```lua
(method) LibQTip-2.0.Cell:SetMaxWidth(maxWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the maximum width of the Cell.

## SetMinWidth


```lua
(method) LibQTip-2.0.Cell:SetMinWidth(minWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the minimum width of the Cell.

## SetRightPadding


```lua
(method) LibQTip-2.0.Cell:SetRightPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the right pixel padding of the Cell.

## SetScript


```lua
(method) LibQTip-2.0.Cell:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: unknown)
  -> cell: LibQTip-2.0.Cell
```

 Assigns a script to the Cell.

@*param* `scriptType` — The ScriptType to assign to the Cell.

@*param* `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@*param* `arg` — Data to be passed to the script function.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## SetText


```lua
(method) LibQTip-2.0.Cell:SetText(text: string)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text displayed on the Cell.

@*param* `text` — The text to display in the Cell.

## SetTextColor


```lua
(method) LibQTip-2.0.Cell:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text color for the Cell.

@*param* `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@*param* `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@*param* `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@*param* `a` — Alpha level of the Cell's text. Defaults to 1.

## Tooltip


```lua
LibQTip-2.0.Tooltip
```

The Tooltip this Cell belongs to.


---

# LibQTip-2.0.CellProvider

## AcquireCell


```lua
(method) LibQTip-2.0.CellProvider:AcquireCell()
  -> cell: LibQTip-2.0.Cell
```

 Acquire a new cell to be displayed in the Tooltip.

 LibQTip manages parent, framelevel, anchors, visibility and size of the Cell.

@*return* `cell` — The acquired cell.

## CellHeap


```lua
LibQTip-2.0.Cell[]
```

Cells available for reuse.

## CellMetatable


```lua
table<"__index", LibQTip-2.0.Cell>
```

The metatable for all Cells from this CellProvider.

## CellPairs


```lua
(method) LibQTip-2.0.CellProvider:CellPairs()
  -> fun(tooltip: table<LibQTip-2.0.Cell, true|nil>, index?: LibQTip-2.0.Cell):LibQTip-2.0.Cell, true|nil
  2. table<LibQTip-2.0.Cell, true|nil>
```

 Return an iterator on currently acquired Cells.

## CellPrototype


```lua
LibQTip-2.0.Cell
```

The prototype for all Cells from this CellProvider.

## Cells


```lua
table<LibQTip-2.0.Cell, true|nil>
```

Cells currently in use.

## GetCellPrototype


```lua
(method) LibQTip-2.0.CellProvider:GetCellPrototype()
  -> cellPrototype: LibQTip-2.0.Cell
  2. cellMetatable: table<"__index", LibQTip-2.0.Cell>
```

 Return the prototype and metatable used to create new Cells.

@*return* `cellPrototype` — The prototype on which Cells are based.

@*return* `cellMetatable` — The metatable used to create a new Cell.

## ReleaseCell


```lua
(method) LibQTip-2.0.CellProvider:ReleaseCell(cell: LibQTip-2.0.Cell)
```

 Release a Cell that LibQTip is no longer using. The Cell has already been hidden, unanchored and orphaned by LibQTip.

@*param* `cell` — The Cell to release.


---

# LibQTip-2.0.ClassIconCell

## CellProvider


```lua
LibQTip-2.0.CellProvider
```

The CellProvider responsible for Cells of this type.

## ColSpan


```lua
integer
```

The number of columns the cell will span. Defaults to 1.

## ColumnIndex


```lua
integer
```

The Column index of Cell.

## FontString


```lua
FontString
```

The FontString used to set and display textual values on the Cell.

## GetContentHeight


```lua
(method) LibQTip-2.0.IconCell:GetContentHeight()
  -> number
```

## GetPosition


```lua
(method) LibQTip-2.0.Cell:GetPosition()
  -> rowIndex: number
  2. columnIndex: number
```

 Returns the Cell's position within the containing Tooltip.

@*return* `rowIndex` — The Row index of Cell.

@*return* `columnIndex` — The Column index of Cell.

## GetSize


```lua
(method) LibQTip-2.0.IconCell:GetSize()
  -> width: number
  2. height: number
```

 Returns the size of the IconCell.

@*return* `width` — The width of the IconCell.

@*return* `height` — The height of the IconCell.

## GetText


```lua
(method) LibQTip-2.0.Cell:GetText()
  -> string
```

 Returns the text of the Cell.

## GetTextColor


```lua
(method) LibQTip-2.0.Cell:GetTextColor()
  -> r: number
  2. g: number
  3. b: number
  4. a: number
```

 Returns the text color of the Cell.

@*return* `r` — Red color value of the Cell's text.

@*return* `g` — Green color value of the Cell's text.

@*return* `b` — Blue color value of the Cell's text.

@*return* `a` — Alpha level of the Cell's text.

## HorizontalJustification


```lua
JustifyH
```

Cell-specific justification to use ("CENTER", "LEFT" or "RIGHT"). Defaults to the justification of the Column where the Cell resides.

## IconTexture


```lua
Texture
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Texture)

## LeftPadding


```lua
integer
```

Pixel padding on the left side of the Cell's value. Defaults to 0.

## MaxWidth


```lua
integer
```

The maximum width (in pixels) of the Cell. If the Cell's value is textual and exceeds this width, it will wrap to a new line. Must not be less than the value of MinWidth.

## MinWidth


```lua
integer
```

The minimum width (in pixels) of the Cell. Must not exceed the value of MaxWidth.

## OnContentChanged


```lua
(method) LibQTip-2.0.Cell:OnContentChanged()
```

 Invoked when the Cell's content changes.

## OnCreation


```lua
(method) LibQTip-2.0.IconCell:OnCreation()
```

## OnRelease


```lua
(method) LibQTip-2.0.IconCell:OnRelease()
```

## RightPadding


```lua
integer
```

Pixel padding on the right side of the Cell's value. Defaults to 0.

## RowIndex


```lua
integer
```

The Row index of Cell.

## SetColSpan


```lua
(method) LibQTip-2.0.Cell:SetColSpan(size: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the number of Columns the Cell will span. Defaults to 1.

@*param* `size` — The number of Columns the Cell will span. Providing a negative or zero size will count back from the rightmost Column and update the ColSpan to its effective value.

## SetColor


```lua
(method) LibQTip-2.0.Cell:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the background color for the Cell.

@*param* `r` — Red color value of the Cell. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the Cell. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the Cell. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the Cell. Defaults to 1.

## SetFont


```lua
(method) LibQTip-2.0.Cell:SetFont(font?: Font|FontObject)
  -> cell: LibQTip-2.0.Cell
```

 Sets FontObject for the Cell's FontString.

@*param* `font` — The rendering Font. Defaults to the Tooltip's DefaultFont or DefaultHeadingFont, depending on the Cell's designation.

```lua
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
font:
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
```

## SetIconSize


```lua
(method) LibQTip-2.0.IconCell:SetIconSize(width: number, height: number)
  -> LibQTip-2.0.IconCell
```

## SetIconTexCoord


```lua
(method) LibQTip-2.0.IconCell:SetIconTexCoord(...number)
  -> LibQTip-2.0.IconCell
```

 Works identically to the default UI's texture:SetTexCoord() API, for the IconCell's IconTexture.

@*param* `...` — Arguments to pass to texture:SetTexCoord()

## SetIconTexture


```lua
(method) LibQTip-2.0.ClassIconCell:SetIconTexture(className: string)
  -> LibQTip-2.0.ClassIconCell
```

## SetJustifyH


```lua
(method) LibQTip-2.0.Cell:SetJustifyH(horizontalJustification: JustifyH)
  -> cell: LibQTip-2.0.Cell
```

 Sets the horizontal justification of the Cell's FontString.

@*param* `horizontalJustification` — Cell-specific justification to use.

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## SetLeftPadding


```lua
(method) LibQTip-2.0.Cell:SetLeftPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the left pixel padding of the Cell.

## SetMaxWidth


```lua
(method) LibQTip-2.0.Cell:SetMaxWidth(maxWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the maximum width of the Cell.

## SetMinWidth


```lua
(method) LibQTip-2.0.Cell:SetMinWidth(minWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the minimum width of the Cell.

## SetRightPadding


```lua
(method) LibQTip-2.0.Cell:SetRightPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the right pixel padding of the Cell.

## SetScript


```lua
(method) LibQTip-2.0.Cell:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: unknown)
  -> cell: LibQTip-2.0.Cell
```

 Assigns a script to the Cell.

@*param* `scriptType` — The ScriptType to assign to the Cell.

@*param* `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@*param* `arg` — Data to be passed to the script function.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## SetText


```lua
(method) LibQTip-2.0.Cell:SetText(text: string)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text displayed on the Cell.

@*param* `text` — The text to display in the Cell.

## SetTextColor


```lua
(method) LibQTip-2.0.Cell:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text color for the Cell.

@*param* `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@*param* `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@*param* `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@*param* `a` — Alpha level of the Cell's text. Defaults to 1.

## Tooltip


```lua
LibQTip-2.0.Tooltip
```

The Tooltip this Cell belongs to.


---

# LibQTip-2.0.Column

## Cells


```lua
LibQTip-2.0.Cell[]
```

Cells indexed by Row.

## GetCell


```lua
(method) LibQTip-2.0.Column:GetCell(rowIndex: integer, cellProvider?: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

@*param* `rowIndex` — Row index of the Cell.

@*param* `cellProvider` — CellProvider to use instead of the default one. Defaults to LibQTip.DefaultCellProvider.

## HorizontalJustification


```lua
JustifyH
```

Default justification to use for Cells in this Column.

## Index


```lua
integer
```

The Column's index on its Tooltip

## SetColor


```lua
(method) LibQTip-2.0.Column:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> column: LibQTip-2.0.Column
```

 Sets the background color for the Column.

@*param* `r` — Red color value of the Column. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the Column. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the Column. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the Column. Defaults to 1.

## SetScript


```lua
(method) LibQTip-2.0.Column:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: unknown)
  -> column: LibQTip-2.0.Column
```

@*param* `scriptType` — The ScriptType to assign to the Column.

@*param* `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@*param* `arg` — Data to be passed to the script function.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## SetTextColor


```lua
(method) LibQTip-2.0.Column:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> column: LibQTip-2.0.Column
```

 Sets the text color for every Cell in the Column.

@*param* `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@*param* `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@*param* `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@*param* `a` — Alpha level of the Cell's text. Defaults to 1.

## Tooltip


```lua
LibQTip-2.0.Tooltip
```

The Column's Tooltip.

## Width


```lua
number
```

Width, in pixels.


---

# LibQTip-2.0.EventName

```lua
LibQTip-2.0.EventName:
    | "OnRegisterCellProvider"
    | "OnReleaseTooltip"
```


```lua
"OnRegisterCellProvider"|"OnReleaseTooltip"
```


---

# LibQTip-2.0.GameIconCell

## CellProvider


```lua
LibQTip-2.0.CellProvider
```

The CellProvider responsible for Cells of this type.

## ColSpan


```lua
integer
```

The number of columns the cell will span. Defaults to 1.

## ColumnIndex


```lua
integer
```

The Column index of Cell.

## FontString


```lua
FontString
```

The FontString used to set and display textual values on the Cell.

## GetContentHeight


```lua
(method) LibQTip-2.0.IconCell:GetContentHeight()
  -> number
```

## GetPosition


```lua
(method) LibQTip-2.0.Cell:GetPosition()
  -> rowIndex: number
  2. columnIndex: number
```

 Returns the Cell's position within the containing Tooltip.

@*return* `rowIndex` — The Row index of Cell.

@*return* `columnIndex` — The Column index of Cell.

## GetSize


```lua
(method) LibQTip-2.0.IconCell:GetSize()
  -> width: number
  2. height: number
```

 Returns the size of the IconCell.

@*return* `width` — The width of the IconCell.

@*return* `height` — The height of the IconCell.

## GetText


```lua
(method) LibQTip-2.0.Cell:GetText()
  -> string
```

 Returns the text of the Cell.

## GetTextColor


```lua
(method) LibQTip-2.0.Cell:GetTextColor()
  -> r: number
  2. g: number
  3. b: number
  4. a: number
```

 Returns the text color of the Cell.

@*return* `r` — Red color value of the Cell's text.

@*return* `g` — Green color value of the Cell's text.

@*return* `b` — Blue color value of the Cell's text.

@*return* `a` — Alpha level of the Cell's text.

## HorizontalJustification


```lua
JustifyH
```

Cell-specific justification to use ("CENTER", "LEFT" or "RIGHT"). Defaults to the justification of the Column where the Cell resides.

## IconTexture


```lua
Texture
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Texture)

## LeftPadding


```lua
integer
```

Pixel padding on the left side of the Cell's value. Defaults to 0.

## MaxWidth


```lua
integer
```

The maximum width (in pixels) of the Cell. If the Cell's value is textual and exceeds this width, it will wrap to a new line. Must not be less than the value of MinWidth.

## MinWidth


```lua
integer
```

The minimum width (in pixels) of the Cell. Must not exceed the value of MaxWidth.

## OnContentChanged


```lua
(method) LibQTip-2.0.Cell:OnContentChanged()
```

 Invoked when the Cell's content changes.

## OnCreation


```lua
(method) LibQTip-2.0.IconCell:OnCreation()
```

## OnRelease


```lua
(method) LibQTip-2.0.IconCell:OnRelease()
```

## RightPadding


```lua
integer
```

Pixel padding on the right side of the Cell's value. Defaults to 0.

## RowIndex


```lua
integer
```

The Row index of Cell.

## SetColSpan


```lua
(method) LibQTip-2.0.Cell:SetColSpan(size: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the number of Columns the Cell will span. Defaults to 1.

@*param* `size` — The number of Columns the Cell will span. Providing a negative or zero size will count back from the rightmost Column and update the ColSpan to its effective value.

## SetColor


```lua
(method) LibQTip-2.0.Cell:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the background color for the Cell.

@*param* `r` — Red color value of the Cell. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the Cell. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the Cell. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the Cell. Defaults to 1.

## SetFont


```lua
(method) LibQTip-2.0.Cell:SetFont(font?: Font|FontObject)
  -> cell: LibQTip-2.0.Cell
```

 Sets FontObject for the Cell's FontString.

@*param* `font` — The rendering Font. Defaults to the Tooltip's DefaultFont or DefaultHeadingFont, depending on the Cell's designation.

```lua
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
font:
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
```

## SetIconSize


```lua
(method) LibQTip-2.0.IconCell:SetIconSize(width: number, height: number)
  -> LibQTip-2.0.IconCell
```

## SetIconTexCoord


```lua
(method) LibQTip-2.0.IconCell:SetIconTexCoord(...number)
  -> LibQTip-2.0.IconCell
```

 Works identically to the default UI's texture:SetTexCoord() API, for the IconCell's IconTexture.

@*param* `...` — Arguments to pass to texture:SetTexCoord()

## SetIconTexture


```lua
(method) LibQTip-2.0.GameIconCell:SetIconTexture(gameTitle: string)
  -> LibQTip-2.0.GameIconCell
```

## SetJustifyH


```lua
(method) LibQTip-2.0.Cell:SetJustifyH(horizontalJustification: JustifyH)
  -> cell: LibQTip-2.0.Cell
```

 Sets the horizontal justification of the Cell's FontString.

@*param* `horizontalJustification` — Cell-specific justification to use.

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## SetLeftPadding


```lua
(method) LibQTip-2.0.Cell:SetLeftPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the left pixel padding of the Cell.

## SetMaxWidth


```lua
(method) LibQTip-2.0.Cell:SetMaxWidth(maxWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the maximum width of the Cell.

## SetMinWidth


```lua
(method) LibQTip-2.0.Cell:SetMinWidth(minWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the minimum width of the Cell.

## SetRightPadding


```lua
(method) LibQTip-2.0.Cell:SetRightPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the right pixel padding of the Cell.

## SetScript


```lua
(method) LibQTip-2.0.Cell:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: unknown)
  -> cell: LibQTip-2.0.Cell
```

 Assigns a script to the Cell.

@*param* `scriptType` — The ScriptType to assign to the Cell.

@*param* `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@*param* `arg` — Data to be passed to the script function.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## SetText


```lua
(method) LibQTip-2.0.Cell:SetText(text: string)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text displayed on the Cell.

@*param* `text` — The text to display in the Cell.

## SetTextColor


```lua
(method) LibQTip-2.0.Cell:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text color for the Cell.

@*param* `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@*param* `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@*param* `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@*param* `a` — Alpha level of the Cell's text. Defaults to 1.

## Tooltip


```lua
LibQTip-2.0.Tooltip
```

The Tooltip this Cell belongs to.


---

# LibQTip-2.0.IconCell

## CellProvider


```lua
LibQTip-2.0.CellProvider
```

The CellProvider responsible for Cells of this type.

## ColSpan


```lua
integer
```

The number of columns the cell will span. Defaults to 1.

## ColumnIndex


```lua
integer
```

The Column index of Cell.

## FontString


```lua
FontString
```

The FontString used to set and display textual values on the Cell.

## GetContentHeight


```lua
(method) LibQTip-2.0.IconCell:GetContentHeight()
  -> number
```

## GetPosition


```lua
(method) LibQTip-2.0.Cell:GetPosition()
  -> rowIndex: number
  2. columnIndex: number
```

 Returns the Cell's position within the containing Tooltip.

@*return* `rowIndex` — The Row index of Cell.

@*return* `columnIndex` — The Column index of Cell.

## GetSize


```lua
(method) LibQTip-2.0.IconCell:GetSize()
  -> width: number
  2. height: number
```

 Returns the size of the IconCell.

@*return* `width` — The width of the IconCell.

@*return* `height` — The height of the IconCell.

## GetText


```lua
(method) LibQTip-2.0.Cell:GetText()
  -> string
```

 Returns the text of the Cell.

## GetTextColor


```lua
(method) LibQTip-2.0.Cell:GetTextColor()
  -> r: number
  2. g: number
  3. b: number
  4. a: number
```

 Returns the text color of the Cell.

@*return* `r` — Red color value of the Cell's text.

@*return* `g` — Green color value of the Cell's text.

@*return* `b` — Blue color value of the Cell's text.

@*return* `a` — Alpha level of the Cell's text.

## HorizontalJustification


```lua
JustifyH
```

Cell-specific justification to use ("CENTER", "LEFT" or "RIGHT"). Defaults to the justification of the Column where the Cell resides.

## IconTexture


```lua
Texture
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Texture)

## LeftPadding


```lua
integer
```

Pixel padding on the left side of the Cell's value. Defaults to 0.

## MaxWidth


```lua
integer
```

The maximum width (in pixels) of the Cell. If the Cell's value is textual and exceeds this width, it will wrap to a new line. Must not be less than the value of MinWidth.

## MinWidth


```lua
integer
```

The minimum width (in pixels) of the Cell. Must not exceed the value of MaxWidth.

## OnContentChanged


```lua
(method) LibQTip-2.0.Cell:OnContentChanged()
```

 Invoked when the Cell's content changes.

## OnCreation


```lua
(method) LibQTip-2.0.IconCell:OnCreation()
```

## OnRelease


```lua
(method) LibQTip-2.0.IconCell:OnRelease()
```

## RightPadding


```lua
integer
```

Pixel padding on the right side of the Cell's value. Defaults to 0.

## RowIndex


```lua
integer
```

The Row index of Cell.

## SetColSpan


```lua
(method) LibQTip-2.0.Cell:SetColSpan(size: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the number of Columns the Cell will span. Defaults to 1.

@*param* `size` — The number of Columns the Cell will span. Providing a negative or zero size will count back from the rightmost Column and update the ColSpan to its effective value.

## SetColor


```lua
(method) LibQTip-2.0.Cell:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the background color for the Cell.

@*param* `r` — Red color value of the Cell. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the Cell. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the Cell. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the Cell. Defaults to 1.

## SetFont


```lua
(method) LibQTip-2.0.Cell:SetFont(font?: Font|FontObject)
  -> cell: LibQTip-2.0.Cell
```

 Sets FontObject for the Cell's FontString.

@*param* `font` — The rendering Font. Defaults to the Tooltip's DefaultFont or DefaultHeadingFont, depending on the Cell's designation.

```lua
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
font:
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
```

## SetIconSize


```lua
(method) LibQTip-2.0.IconCell:SetIconSize(width: number, height: number)
  -> LibQTip-2.0.IconCell
```

## SetIconTexCoord


```lua
(method) LibQTip-2.0.IconCell:SetIconTexCoord(...number)
  -> LibQTip-2.0.IconCell
```

 Works identically to the default UI's texture:SetTexCoord() API, for the IconCell's IconTexture.

@*param* `...` — Arguments to pass to texture:SetTexCoord()

## SetIconTexture


```lua
(method) LibQTip-2.0.IconCell:SetIconTexture(texturePath: string)
  -> LibQTip-2.0.IconCell
```

## SetJustifyH


```lua
(method) LibQTip-2.0.Cell:SetJustifyH(horizontalJustification: JustifyH)
  -> cell: LibQTip-2.0.Cell
```

 Sets the horizontal justification of the Cell's FontString.

@*param* `horizontalJustification` — Cell-specific justification to use.

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## SetLeftPadding


```lua
(method) LibQTip-2.0.Cell:SetLeftPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the left pixel padding of the Cell.

## SetMaxWidth


```lua
(method) LibQTip-2.0.Cell:SetMaxWidth(maxWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the maximum width of the Cell.

## SetMinWidth


```lua
(method) LibQTip-2.0.Cell:SetMinWidth(minWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the minimum width of the Cell.

## SetRightPadding


```lua
(method) LibQTip-2.0.Cell:SetRightPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the right pixel padding of the Cell.

## SetScript


```lua
(method) LibQTip-2.0.Cell:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: unknown)
  -> cell: LibQTip-2.0.Cell
```

 Assigns a script to the Cell.

@*param* `scriptType` — The ScriptType to assign to the Cell.

@*param* `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@*param* `arg` — Data to be passed to the script function.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## SetText


```lua
(method) LibQTip-2.0.Cell:SetText(text: string)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text displayed on the Cell.

@*param* `text` — The text to display in the Cell.

## SetTextColor


```lua
(method) LibQTip-2.0.Cell:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text color for the Cell.

@*param* `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@*param* `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@*param* `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@*param* `a` — Alpha level of the Cell's text. Defaults to 1.

## Tooltip


```lua
LibQTip-2.0.Tooltip
```

The Tooltip this Cell belongs to.


---

# LibQTip-2.0.ReleaseHandler


```lua
fun(frame: Frame, delay: number)
```


---

# LibQTip-2.0.Row

## Cells


```lua
(LibQTip-2.0.Cell|nil)[]
```

Cells indexed by Column.

## ColSpanCells


```lua
(true|nil)[]
```

A value of true means the Column index is part of a ColSpan.

## GetCell


```lua
(method) LibQTip-2.0.Row:GetCell(columnIndex: integer, cellProvider?: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

@*param* `columnIndex` — Column index of the Cell.

@*param* `cellProvider` — The CellProvider to use. Defaults to the Cell's Tooltip's default CellProvider.

## Height


```lua
number
```

Height, in pixels.

## Index


```lua
integer
```

The Row's index on its Tooltip

## IsHeading


```lua
true
```

Determines whether the Tooltip's DefaultFont or DefaultHeadingFont should be used for Cells in this Row.

## SetColor


```lua
(method) LibQTip-2.0.Row:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Row
```

 Sets the background color for the Row.

@*param* `r` — Red color value of the Row. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the Row. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the Row. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the Row. Defaults to 1.

## SetScript


```lua
(method) LibQTip-2.0.Row:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: string)
  -> LibQTip-2.0.Row
```

 Assigns a script to the Row.

@*param* `scriptType` — The column ScriptType.

@*param* `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@*param* `arg` — Data to be passed to the script handler.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## SetTextColor


```lua
(method) LibQTip-2.0.Row:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Row
```

 Sets the text color for every Cell in the Row.

@*param* `r` — Red color value of the Row's text. Defaults to the red value of the Tooltip's default Font.

@*param* `g` — Green color value of the Row's text. Defaults to the green value of the Tooltip's default Font.

@*param* `b` — Blue color value of the Row's text. Defaults to the blue value of the Tooltip's default Font.

@*param* `a` — Alpha level of the Row's text. Defaults to 1.

## Tooltip


```lua
LibQTip-2.0.Tooltip
```

The Row's Tooltip.


---

# LibQTip-2.0.ScriptFrame

## Tooltip


```lua
LibQTip-2.0.Tooltip
```


---

# LibQTip-2.0.ScriptManager

## CallScriptHandler


```lua
(method) LibQTip-2.0.ScriptManager:CallScriptHandler(frame: LibQTip-2.0.ScriptFrame, scriptType: LibQTip-2.0.ScriptType, ...any)
```

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## ClearScripts


```lua
(method) LibQTip-2.0.ScriptManager:ClearScripts(frame: LibQTip-2.0.ScriptFrame)
```

 Clears all scripts matching a LibQTip-2.0.ScriptType from the frame.

## FrameScriptMetadata


```lua
table<LibQTip-2.0.ScriptFrame, (LibQTip-2.0.ScriptTypeMetadata)?>
```

## RawSetScript


```lua
(method) LibQTip-2.0.ScriptManager:RawSetScript(frame: Frame, scriptType: ScriptFrame, handler?: function)
```

```lua
scriptType:
    | "OnLoad" -- ScriptObject
    | "OnUpdate" -- ScriptObject
    | "OnLoad" -- ScriptObject
    | "OnUpdate" -- ScriptObject
    | "OnAttributeChanged" -- Frame
    | "OnChar" -- Frame
    | "OnDisable" -- Frame
    | "OnDragStart" -- Frame
    | "OnDragStop" -- Frame
    | "OnEnable" -- Frame
    | "OnEnter" -- Frame
    | "OnEvent" -- Frame
    | "OnGamePadButtonDown" -- Frame
    | "OnGamePadButtonUp" -- Frame
    | "OnGamePadStick" -- Frame
    | "OnHide" -- Frame
    | "OnHyperlinkClick" -- Frame
    | "OnHyperlinkEnter" -- Frame
    | "OnHyperlinkLeave" -- Frame
    | "OnKeyDown" -- Frame
    | "OnKeyUp" -- Frame
    | "OnLeave" -- Frame
    | "OnMouseDown" -- Frame
    | "OnMouseUp" -- Frame
    | "OnMouseWheel" -- Frame
    | "OnReceiveDrag" -- Frame
    | "OnShow" -- Frame
    | "OnSizeChanged" -- Frame
    | "OnAttributeChanged" -- Frame
    | "OnChar" -- Frame
    | "OnDisable" -- Frame
    | "OnDragStart" -- Frame
    | "OnDragStop" -- Frame
    | "OnEnable" -- Frame
    | "OnEnter" -- Frame
    | "OnEvent" -- Frame
    | "OnGamePadButtonDown" -- Frame
    | "OnGamePadButtonUp" -- Frame
    | "OnGamePadStick" -- Frame
    | "OnHide" -- Frame
    | "OnHyperlinkClick" -- Frame
    | "OnHyperlinkEnter" -- Frame
    | "OnHyperlinkLeave" -- Frame
    | "OnKeyDown" -- Frame
    | "OnKeyUp" -- Frame
    | "OnLeave" -- Frame
    | "OnMouseDown" -- Frame
    | "OnMouseUp" -- Frame
    | "OnMouseWheel" -- Frame
    | "OnReceiveDrag" -- Frame
    | "OnShow" -- Frame
    | "OnSizeChanged" -- Frame
```

## SetScript


```lua
(method) LibQTip-2.0.ScriptManager:SetScript(frame: LibQTip-2.0.ScriptFrame, scriptType: LibQTip-2.0.ScriptType, handler?: fun(arg: any, ...any), ...unknown)
```

@*param* `...` — Data to be passed to the script function.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```


---

# LibQTip-2.0.ScriptMetadata

## Handler


```lua
fun(frame: LibQTip-2.0.ScriptFrame, ...any)
```

## Parameters


```lua
table?
```


---

# LibQTip-2.0.ScriptType

```lua
LibQTip-2.0.ScriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```


```lua
"OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag"
```


---

# LibQTip-2.0.ScriptTypeMetadata


```lua
table<LibQTip-2.0.ScriptType, (LibQTip-2.0.ScriptMetadata)?>
```


---

# LibQTip-2.0.Slider

## ScrollFrame


```lua
ScrollFrame
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_ScrollFrame)


---

# LibQTip-2.0.Timer

## AlternateFrame


```lua
Frame?
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Frame)

## CheckElapsed


```lua
number
```

## Delay


```lua
number
```

## Elapsed


```lua
number
```

## Tooltip


```lua
LibQTip-2.0.Tooltip
```


---

# LibQTip-2.0.Tooltip

## AddColumn


```lua
(method) LibQTip-2.0.Tooltip:AddColumn(horizontalJustification?: JustifyH)
  -> LibQTip-2.0.Column
```

 Add a new Column to the right of the Tooltip.

@*param* `horizontalJustification` — The horizontal justification of Cells in this Column ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## AddHeadingRow


```lua
(method) LibQTip-2.0.Tooltip:AddHeadingRow(...string)
  -> row: LibQTip-2.0.Row
```

 Add a new heading Row at the bottom of the Tooltip.

 Provided values are displayed on the Row using the DefaultHeadingFont. Nil values are ignored.

 If the number of values is greater than the number of Columns, an error is raised.

@*param* `...` — Value to be displayed in each Column of the Row.

## AddRow


```lua
(method) LibQTip-2.0.Tooltip:AddRow(...string)
  -> row: LibQTip-2.0.Row
```

 Add a new Row at the bottom of the Tooltip.

 Provided values are displayed on the Row with the regular Font. Nil values are ignored.

 If the number of values is greater than the number of Columns, an error is raised.

@*param* `...` — Value to be displayed in each Column of the Row.

## AddSeparator


```lua
(method) LibQTip-2.0.Tooltip:AddSeparator(height?: number, r?: number, g?: number, b?: number, a?: number)
  -> row: LibQTip-2.0.Row
```

 Adds a graphical separator Row at the bottom of the Tooltip.

@*param* `height` — Height, in pixels, of the separator. Defaults to 1.

@*param* `r` — Red color value of the separator. Defaults to NORMAL_FONT_COLOR.r

@*param* `g` — Green color value of the separator. Defaults to NORMAL_FONT_COLOR.g

@*param* `b` — Blue color value of the separator. Defaults to NORMAL_FONT_COLOR.b

@*param* `a` — Alpha level of the separator. Defaults to 1.

## AutoHideTimerFrame


```lua
LibQTip-2.0.Timer
```

Allocated when :SetAutoHideDelay is used.

## Clear


```lua
(method) LibQTip-2.0.Tooltip:Clear()
  -> LibQTip-2.0.Tooltip
```

 Reset the contents of the Tootip. The Column layout is preserved but all Rows are removed.

## ColSpanWidths


```lua
table<string, number|nil>
```

Widths of ColSpans, keyed by index range.

## Columns


```lua
(LibQTip-2.0.Column|nil)[]
```

Columns allocated to the Tooltip.

## DefaultCellProvider


```lua
LibQTip-2.0.CellProvider
```

The default CellProvider to use for Cells allocated to the Tooltip.

## DefaultFont


```lua
Font
```

The default font used for Rows.

## DefaultHeadingFont


```lua
Font
```

The default font used for heading Rows.

## GetColumn


```lua
(method) LibQTip-2.0.Tooltip:GetColumn(columnIndex: integer)
  -> LibQTip-2.0.Column
```

 Returns the Column at the given index.

## GetColumnCount


```lua
(method) LibQTip-2.0.Tooltip:GetColumnCount()
  -> columnCount: number
```

 Returns the total number of Columns on the Tooltip.

## GetDefaultCellProvider


```lua
(method) LibQTip-2.0.Tooltip:GetDefaultCellProvider()
  -> LibQTip-2.0.CellProvider
```

 Returns the CellProvider used for Cell functionality.

## GetDefaultFont


```lua
(method) LibQTip-2.0.Tooltip:GetDefaultFont()
  -> Font
```

 Return the Font used for regular Rows.

## GetDefaultHeadingFont


```lua
(method) LibQTip-2.0.Tooltip:GetDefaultHeadingFont()
  -> Font
```

 Return the Tooltip's DefaultHeadingFont used for heading Rows.

## GetRow


```lua
(method) LibQTip-2.0.Tooltip:GetRow(rowIndex: integer)
  -> LibQTip-2.0.Row
```

 Returns the Row at the given index.

## GetRowCount


```lua
(method) LibQTip-2.0.Tooltip:GetRowCount()
  -> rowCount: number
```

 Returns the total number of Rows on the Tooltip.

## Height


```lua
number
```

Height, in pixels.

## HighlightFrame


```lua
Frame
```

The Frame for the HighlightTexture. Used for mouse-enabled Scripts.

## HighlightTexture


```lua
Texture
```

The texture used for Frames with mouse-enabled Scripts set on them.

## HookScript


```lua
(method) LibQTip-2.0.Tooltip:HookScript()
```

 Disallow the use of the HookScript method to avoid one AddOn breaking all others.

## HorizontalCellMargin


```lua
number
```

Horizontal Cell margin, in pixels.

## IsAcquiredBy


```lua
(method) LibQTip-2.0.Tooltip:IsAcquiredBy(key: string)
  -> boolean
```

 Determine whether or not the Tooltip has been acquired by the specified key.

@*param* `key` — The key to check.

## Key


```lua
string
```

The key used to acquire the Tooltip.

## Release


```lua
(method) LibQTip-2.0.Tooltip:Release()
```

 Convenience wrapper on LibQTip to release the Tooltip.

## Rows


```lua
(LibQTip-2.0.Row|nil)[]
```

Rows allocated to the Tooltip.

## Scripts


```lua
table<LibQTip-2.0.ScriptType, true|nil>
```

Currently-set Scripts on the Tooltip.

## ScrollChild


```lua
Frame
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Frame)

## ScrollFrame


```lua
ScrollFrame
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_ScrollFrame)

## ScrollStep


```lua
number
```

## SetAutoHideDelay


```lua
(method) LibQTip-2.0.Tooltip:SetAutoHideDelay(delay?: number, alternateFrame?: Frame)
  -> LibQTip-2.0.Tooltip
```

 Sets the length of time in which the mouse pointer can be outside of the Tooltip, or an alternate Frame, before the Tooltip is automatically hidden and then released.

@*param* `delay` — Whole or fractional seconds.

@*param* `alternateFrame` — If specified, the Tooltip will not be automatically hidden while the mouse pointer is over it.

@*param* `releaseHandler` — Called when the Tooltip is released. Generally used to clean up a reference an AddOn has to the Tooltip, since another AddOn can subsequently acquire it.

 Usage:

 :SetAutoHideDelay(0.25) => hides after 0.25sec outside of the tooltip

 :SetAutoHideDelay(0.25, someFrame) => hides after 0.25sec outside of both the tooltip and someFrame

 :SetAutoHideDelay() => disable auto-hiding (default)

## SetCellMarginH


```lua
(method) LibQTip-2.0.Tooltip:SetCellMarginH(size: integer)
  -> LibQTip-2.0.Tooltip
```

 Sets the horizontal margin size of all Cells within the Tooltip.

 This method can only be used before Rows have been added.

@*param* `size` — The desired margin size. Must be a positive number or zero.

## SetCellMarginV


```lua
(method) LibQTip-2.0.Tooltip:SetCellMarginV(size: integer)
  -> LibQTip-2.0.Tooltip
```

 Sets the vertical margin size of all Cells within the Tooltip.

 This method can only be used before Rows have been added.

@*param* `size` — The desired margin size. Must be a positive number or zero.

## SetColumnLayout


```lua
(method) LibQTip-2.0.Tooltip:SetColumnLayout(columnCount: number, ...JustifyH)
  -> LibQTip-2.0.Tooltip
```

 Ensure the Tooltip has at least the passed number of Columns.

 The justification of existing Columns is reset to any passed values, or to "LEFT" if none are provided.

@*param* `columnCount` — Minimum number of columns

@*param* `...` — Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

 ***
 Example Tooltip with 5 columns justified as left, center, left, left, left:
 ``` lua
 tooltip:SetColumnLayout(5, "LEFT", "CENTER")
 ```
 ***

```lua
...(param):
    | "LEFT"
    | "RIGHT"
    | "CENTER"
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## SetDefaultCellProvider


```lua
(method) LibQTip-2.0.Tooltip:SetDefaultCellProvider(cellProvider: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Tooltip
```

 Define the CellProvider to be used for all Cell functionality.

@*param* `cellProvider` — The new default CellProvider.

## SetDefaultFont


```lua
(method) LibQTip-2.0.Tooltip:SetDefaultFont(font: Font|FontObject)
  -> LibQTip-2.0.Tooltip
```

 Define the Font used when adding new Rows.

@*param* `font` — The new default [Font](https://wowpedia.fandom.com/wiki/UIOBJECT_Font).

```lua
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
font:
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
```

## SetDefaultHeadingFont


```lua
(method) LibQTip-2.0.Tooltip:SetDefaultHeadingFont(font: Font|FontObject)
  -> LibQTip-2.0.Tooltip
```

 Define the Font used when adding new heading Rows.

@*param* `font` — The new default heading [Font](https://wowpedia.fandom.com/wiki/UIOBJECT_Font).

```lua
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
-- [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)
font:
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
    | "AchievementCriteriaFont"
    | "AchievementDateFont"
    | "AchievementDescriptionFont"
    | "AchievementFont_Small"
    | "AchievementPointsFont"
    | "AchievementPointsFontSmall"
    | "ArtifactAppearanceSetHighlightFont"
    | "ArtifactAppearanceSetNormalFont"
    | "BossEmoteNormalHuge"
    | "ChatBubbleFont"
    | "ChatFontNormal"
    | "ChatFontSmall"
    | "CombatLogFont"
    | "CombatTextFont"
    | "CombatTextFontOutline"
    | "CommentatorCCFont"
    | "CommentatorDampeningFont"
    | "CommentatorFontMedium"
    | "CommentatorFontSmall"
    | "CommentatorTeamNameFont"
    | "CommentatorTeamScoreFont"
    | "CommentatorVictoryFanfare"
    | "CommentatorVictoryFanfareTeam"
    | "ConsoleFontNormal"
    | "ConsoleFontSmall"
    | "CoreAbilityFont"
    | "DestinyFontHuge"
    | "DestinyFontLarge"
    | "DestinyFontMed"
    | "DialogButtonHighlightText"
    | "DialogButtonNormalText"
    | "ErrorFont"
    | "Fancy12Font"
    | "Fancy14Font"
    | "Fancy16Font"
    | "Fancy18Font"
    | "Fancy20Font"
    | "Fancy22Font"
    | "Fancy24Font"
    | "Fancy27Font"
    | "Fancy30Font"
    | "Fancy32Font"
    | "Fancy48Font"
    | "FocusFontSmall"
    | "FriendsFont_11"
    | "FriendsFont_Large"
    | "FriendsFont_Normal"
    | "FriendsFont_Small"
    | "FriendsFont_UserText"
    | "Game10Font_o1"
    | "Game11Font"
    | "Game11Font_o1"
    | "Game11Font_Shadow"
    | "Game120Font"
    | "Game12Font"
    | "Game12Font_o1"
    | "Game13Font"
    | "Game13Font_o1"
    | "Game13FontShadow"
    | "Game15Font"
    | "Game15Font_o1"
    | "Game16Font"
    | "Game17Font_Shadow"
    | "Game18Font"
    | "Game20Font"
    | "Game24Font"
    | "Game27Font"
    | "Game30Font"
    | "Game32Font"
    | "Game32Font_Shadow2"
    | "Game36Font"
    | "Game36Font_Shadow2"
    | "Game40Font"
    | "Game40Font_Shadow2"
    | "Game42Font"
    | "Game46Font"
    | "Game46Font_Shadow2"
    | "Game48Font"
    | "Game48FontShadow"
    | "Game52Font_Shadow2"
    | "Game58Font_Shadow2"
    | "Game60Font"
    | "Game69Font_Shadow2"
    | "Game72Font"
    | "Game72Font_Shadow"
    | "GameFont72Highlight"
    | "GameFont72HighlightShadow"
    | "GameFont72Normal"
    | "GameFont72NormalShadow"
    | "GameFont_Gigantic"
    | "GameFontBlack"
    | "GameFontBlackMedium"
    | "GameFontBlackSmall"
    | "GameFontBlackSmall2"
    | "GameFontBlackTiny"
    | "GameFontBlackTiny2"
    | "GameFontDarkGraySmall"
    | "GameFontDisable"
    | "GameFontDisableHuge"
    | "GameFontDisableLarge"
    | "GameFontDisableLeft"
    | "GameFontDisableMed2"
    | "GameFontDisableMed3"
    | "GameFontDisableOutline22"
    | "GameFontDisableSmall"
    | "GameFontDisableSmall2"
    | "GameFontDisableSmallLeft"
    | "GameFontDisableTiny"
    | "GameFontDisableTiny2"
    | "GameFontGreen"
    | "GameFontGreenLarge"
    | "GameFontGreenSmall"
    | "GameFontHighlight"
    | "GameFontHighlightCenter"
    | "GameFontHighlightExtraSmall"
    | "GameFontHighlightExtraSmallLeft"
    | "GameFontHighlightExtraSmallLeftTop"
    | "GameFontHighlightHuge"
    | "GameFontHighlightHuge2"
    | "GameFontHighlightLarge"
    | "GameFontHighlightLarge2"
    | "GameFontHighlightLeft"
    | "GameFontHighlightMed2"
    | "GameFontHighlightMedium"
    | "GameFontHighlightOutline"
    | "GameFontHighlightOutline22"
    | "GameFontHighlightRight"
    | "GameFontHighlightShadowHuge2"
    | "GameFontHighlightShadowOutline22"
    | "GameFontHighlightSmall"
    | "GameFontHighlightSmall2"
    | "GameFontHighlightSmallLeft"
    | "GameFontHighlightSmallLeftTop"
    | "GameFontHighlightSmallOutline"
    | "GameFontHighlightSmallRight"
    | "GameFontNormal"
    | "GameFontNormal_NoShadow"
    | "GameFontNormalCenter"
    | "GameFontNormalGraySmall"
    | "GameFontNormalHuge"
    | "GameFontNormalHuge2"
    | "GameFontNormalHuge3"
    | "GameFontNormalHuge3Outline"
    | "GameFontNormalHuge4"
    | "GameFontNormalHuge4Outline"
    | "GameFontNormalHugeBlack"
    | "GameFontNormalHugeOutline"
    | "GameFontNormalLarge"
    | "GameFontNormalLarge2"
    | "GameFontNormalLargeLeft"
    | "GameFontNormalLargeLeftTop"
    | "GameFontNormalLargeOutline"
    | "GameFontNormalLeft"
    | "GameFontNormalLeftBottom"
    | "GameFontNormalLeftGreen"
    | "GameFontNormalLeftGrey"
    | "GameFontNormalLeftLightGreen"
    | "GameFontNormalLeftOrange"
    | "GameFontNormalLeftRed"
    | "GameFontNormalLeftYellow"
    | "GameFontNormalMed1"
    | "GameFontNormalMed2"
    | "GameFontNormalMed2Outline"
    | "GameFontNormalMed3"
    | "GameFontNormalMed3Outline"
    | "GameFontNormalOutline"
    | "GameFontNormalOutline22"
    | "GameFontNormalRight"
    | "GameFontNormalShadowHuge2"
    | "GameFontNormalShadowOutline22"
    | "GameFontNormalSmall"
    | "GameFontNormalSmall2"
    | "GameFontNormalSmallBattleNetBlueLeft"
    | "GameFontNormalSmallLeft"
    | "GameFontNormalTiny"
    | "GameFontNormalTiny2"
    | "GameFontNormalWTF2"
    | "GameFontNormalWTF2Outline"
    | "GameFontRed"
    | "GameFontRedLarge"
    | "GameFontRedSmall"
    | "GameFontWhite"
    | "GameFontWhiteSmall"
    | "GameFontWhiteTiny"
    | "GameFontWhiteTiny2"
    | "GameNormalNumberFont"
    | "GameTooltipHeader"
    | "GameTooltipHeaderText"
    | "GameTooltipText"
    | "GameTooltipTextSmall"
    | "IMEHighlight"
    | "IMENormal"
    | "InvoiceFont_Med"
    | "InvoiceFont_Small"
    | "InvoiceTextFontNormal"
    | "InvoiceTextFontSmall"
    | "ItemTextFontNormal"
    | "MailFont_Large"
    | "MailTextFontNormal"
    | "MissionCombatTextFontOutline"
    | "MovieSubtitleFont"
    | "NewSubSpellFont"
    | "Number11Font"
    | "Number11FontWhite"
    | "Number12Font"
    | "Number12Font_o1"
    | "Number13Font"
    | "Number13FontGray"
    | "Number13FontRed"
    | "Number13FontWhite"
    | "Number13FontYellow"
    | "Number14FontGray"
    | "Number14FontGreen"
    | "Number14FontRed"
    | "Number14FontWhite"
    | "Number15Font"
    | "Number15FontWhite"
    | "Number16Font"
    | "Number18Font"
    | "Number18FontWhite"
    | "NumberFont_GameNormal"
    | "NumberFont_Normal_Med"
    | "NumberFont_Outline_Huge"
    | "NumberFont_Outline_Large"
    | "NumberFont_Outline_Med"
    | "NumberFont_OutlineThick_Mono_Small"
    | "NumberFont_Shadow_Large"
    | "NumberFont_Shadow_Med"
    | "NumberFont_Shadow_Small"
    | "NumberFont_Shadow_Tiny"
    | "NumberFont_Small"
    | "NumberFontNormal"
    | "NumberFontNormalGray"
    | "NumberFontNormalHuge"
    | "NumberFontNormalLarge"
    | "NumberFontNormalLargeRight"
    | "NumberFontNormalLargeRightGray"
    | "NumberFontNormalLargeRightRed"
    | "NumberFontNormalLargeRightYellow"
    | "NumberFontNormalLargeYellow"
    | "NumberFontNormalRight"
    | "NumberFontNormalRightGray"
    | "NumberFontNormalRightGreen"
    | "NumberFontNormalRightRed"
    | "NumberFontNormalRightYellow"
    | "NumberFontNormalSmall"
    | "NumberFontNormalSmallGray"
    | "NumberFontNormalYellow"
    | "NumberFontSmallBattleNetBlueLeft"
    | "NumberFontSmallWhiteLeft"
    | "NumberFontSmallYellowLeft"
    | "ObjectiveFont"
    | "OptionsFontHighlight"
    | "OptionsFontHighlightSmall"
    | "OptionsFontLarge"
    | "OptionsFontLeft"
    | "OptionsFontSmall"
    | "OptionsFontSmallLeft"
    | "PriceFont"
    | "PriceFontGray"
    | "PriceFontGreen"
    | "PriceFontRed"
    | "PriceFontWhite"
    | "PriceFontYellow"
    | "PVPInfoTextFont"
    | "QuestDifficulty_Difficult"
    | "QuestDifficulty_Header"
    | "QuestDifficulty_Impossible"
    | "QuestDifficulty_Standard"
    | "QuestDifficulty_Trivial"
    | "QuestDifficulty_VeryDifficult"
    | "QuestFont"
    | "QuestFont_30"
    | "QuestFont_39"
    | "QuestFont_Enormous"
    | "QuestFont_Huge"
    | "QuestFont_Large"
    | "QuestFont_Outline_Huge"
    | "QuestFont_Shadow_Enormous"
    | "QuestFont_Shadow_Huge"
    | "QuestFont_Shadow_Small"
    | "QuestFont_Shadow_Super_Huge"
    | "QuestFont_Super_Huge"
    | "QuestFont_Super_Huge_Outline"
    | "QuestFontHighlightHuge"
    | "QuestFontLeft"
    | "QuestFontNormalHuge"
    | "QuestFontNormalLarge"
    | "QuestFontNormalSmall"
    | "QuestMapRewardsFont"
    | "QuestTitleFont"
    | "QuestTitleFontBlackShadow"
    | "ReputationDetailFont"
    | "SpellFont_Small"
    | "SplashHeaderFont"
    | "SubSpellFont"
    | "SubZoneTextFont"
    | "System15Font"
    | "System_IME"
    | "SystemFont22_Outline"
    | "SystemFont22_Shadow_Outline"
    | "SystemFont_Huge1"
    | "SystemFont_Huge1_Outline"
    | "SystemFont_Huge2"
    | "SystemFont_Huge4"
    | "SystemFont_InverseShadow_Small"
    | "SystemFont_Large"
    | "SystemFont_LargeNamePlate"
    | "SystemFont_LargeNamePlateFixed"
    | "SystemFont_Med1"
    | "SystemFont_Med2"
    | "SystemFont_Med3"
    | "SystemFont_NamePlate"
    | "SystemFont_NamePlateCastBar"
    | "SystemFont_NamePlateFixed"
    | "SystemFont_Outline"
    | "SystemFont_Outline_Small"
    | "SystemFont_Outline_WTF2"
    | "SystemFont_OutlineThick_Huge2"
    | "SystemFont_OutlineThick_Huge4"
    | "SystemFont_OutlineThick_WTF"
    | "SystemFont_Shadow_Huge1"
    | "SystemFont_Shadow_Huge2"
    | "SystemFont_Shadow_Huge2_Outline"
    | "SystemFont_Shadow_Huge3"
    | "SystemFont_Shadow_Huge4"
    | "SystemFont_Shadow_Huge4_Outline"
    | "SystemFont_Shadow_Large"
    | "SystemFont_Shadow_Large2"
    | "SystemFont_Shadow_Large_Outline"
    | "SystemFont_Shadow_Med1"
    | "SystemFont_Shadow_Med1_Outline"
    | "SystemFont_Shadow_Med2"
    | "SystemFont_Shadow_Med2_Outline"
    | "SystemFont_Shadow_Med3"
    | "SystemFont_Shadow_Med3_Outline"
    | "SystemFont_Shadow_Outline_Huge3"
    | "SystemFont_Shadow_Small"
    | "SystemFont_Shadow_Small2"
    | "SystemFont_Small"
    | "SystemFont_Small2"
    | "SystemFont_Tiny"
    | "SystemFont_Tiny2"
    | "SystemFont_World"
    | "SystemFont_World_ThickOutline"
    | "SystemFont_WTF2"
    | "TextStatusBarText"
    | "TextStatusBarTextLarge"
    | "Tooltip_Med"
    | "Tooltip_Small"
    | "VehicleMenuBarStatusBarText"
    | "WhiteNormalNumberFont"
    | "WorldMapTextFont"
    | "ZoneTextFont"
```

## SetHighlightTexCoord


```lua
(method) LibQTip-2.0.Tooltip:SetHighlightTexCoord(...number)
  -> LibQTip-2.0.Tooltip
```

 Works identically to the default UI's texture:SetTexCoord() API, for the Tooltip's highlight Texture.

@*param* `...` — Arguments to pass to texture:SetTexCoord()

## SetHighlightTexture


```lua
(method) LibQTip-2.0.Tooltip:SetHighlightTexture(...string)
  -> LibQTip-2.0.Tooltip
```

 Sets the Texture of the highlight when mousing over a Row or Cell that has a script assigned to it.

 Works identically to the default UI's texture:SetTexture() API.

@*param* `...` — Arguments to pass to texture:SetTexture()

## SetScript


```lua
(method) LibQTip-2.0.Tooltip:SetScript(scriptType: "OnMouseWheel"|LibQTip-2.0.ScriptType, handler?: fun(arg: any, ...any))
  -> LibQTip-2.0.Tooltip
```

 Assigns a script to the Tooltip.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
    | "OnMouseWheel"
```

## SetScrollStep


```lua
(method) LibQTip-2.0.Tooltip:SetScrollStep(step: number)
  -> LibQTip-2.0.Tooltip
```

 Set the step size for the scroll bar

@*param* `step` — The new step size.

## Slider


```lua
LibQTip-2.0.Slider
```

The Slider used to control scrolling within the Tooltip.

## SmartAnchorTo


```lua
(method) LibQTip-2.0.Tooltip:SmartAnchorTo(frame: Frame)
  -> LibQTip-2.0.Tooltip
```

 Anchor the Tooltip to the given Frame, ensuring that it is always on screen.

@*param* `frame` — The Frame that will serve as the Tooltip anchor.

## UpdateScrolling


```lua
(method) LibQTip-2.0.Tooltip:UpdateScrolling(maxHeight?: number)
  -> LibQTip-2.0.Tooltip
```

 Resizes the Tooltip to fit the screen and show a scrollbar if needed.

@*param* `maxHeight` — Maximum Tooltip height, in pixels.

## VerticalCellMargin


```lua
number
```

Vertical Cell margin, in pixels.

## Width


```lua
number
```

Width, in pixels.


---

# LibQTip-2.0.TooltipManager

## AcquireCell


```lua
(method) LibQTip-2.0.TooltipManager:AcquireCell(tooltip: LibQTip-2.0.Tooltip, row: LibQTip-2.0.Row, column: LibQTip-2.0.Column, cellProvider: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

 Returns a Cell for the given Tooltip from the given CellProvider.

@*param* `row` — The Row containing the Cell.

@*param* `column` — The Column containing the Cell.

## AcquireColumn


```lua
(method) LibQTip-2.0.TooltipManager:AcquireColumn(tooltip: LibQTip-2.0.Tooltip, columnIndex: integer, horizontalJustification: JustifyH)
  -> LibQTip-2.0.Column
```

 Returns a Column at the given index for the given Tooltip.

@*param* `tooltip` — The tooltip for which the Column is being acquired

@*param* `columnIndex` — Column number to set.

@*param* `horizontalJustification` — The horizontal justification of cells in this column ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## AcquireRow


```lua
(method) LibQTip-2.0.TooltipManager:AcquireRow(tooltip: LibQTip-2.0.Tooltip, rowIndex: integer)
  -> LibQTip-2.0.Row
```

 Returns a Row at the given index for the given Tooltip.

## AcquireTimer


```lua
(method) LibQTip-2.0.TooltipManager:AcquireTimer(tooltip: LibQTip-2.0.Tooltip)
  -> LibQTip-2.0.Timer
```

 Returns a Timer for the given Tooltip.

## AcquireTooltip


```lua
(method) LibQTip-2.0.TooltipManager:AcquireTooltip(key: string)
  -> LibQTip-2.0.Tooltip
```

 Returns a Tooltip.

## ActiveReleases


```lua
table<LibQTip-2.0.Tooltip, true|nil>
```

## ActiveTooltips


```lua
table<string, LibQTip-2.0.Tooltip|nil>
```

## AdjustCellSizes


```lua
(method) LibQTip-2.0.TooltipManager:AdjustCellSizes(tooltip: LibQTip-2.0.Tooltip)
```

 Sets the widths of Cells and heights of Rows within the Tooltip, based on Cell contents.

## AdjustColumnWidth


```lua
(method) LibQTip-2.0.TooltipManager:AdjustColumnWidth(column: LibQTip-2.0.Column, width: number)
```

 Sets the width of the provided Column to the specified value.

  Nothing will be done if the provided value is less than or equal to the current Column width.

## AdjustTooltipSize


```lua
(method) LibQTip-2.0.TooltipManager:AdjustTooltipSize(tooltip: LibQTip-2.0.Tooltip)
```

 Add 2 pixels to height so dangling letters (g, y, p, j, etc) are not clipped.

## CleanupLayouts


```lua
(method) LibQTip-2.0.TooltipManager:CleanupLayouts()
```

 Adjusts Cell sizes for all Tooltips in the LayoutRegistry.

## ColumnHeap


```lua
LibQTip-2.0.Column[]
```

## ColumnMetatable


```lua
table<"__index", LibQTip-2.0.Column>
```

## ColumnPrototype


```lua
LibQTip-2.0.Column
```

## DefaultBackdrop


```lua
backdropInfo
```

## DefaultHighlightTexturePath


```lua
string
```

## LayoutRegistry


```lua
table<LibQTip-2.0.Tooltip, true|nil>
```

## PixelSize


```lua
TooltipPixelSize
```

## RegisterForCleanup


```lua
(method) LibQTip-2.0.TooltipManager:RegisterForCleanup(tooltip: LibQTip-2.0.Tooltip)
```

 Adds a Tooltip to the LayoutRegistry for cleanup.

## ReleaseCell


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseCell(cell: LibQTip-2.0.Cell)
```

 Releases a Cell to its CellProvider.

## ReleaseColumn


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseColumn(column: LibQTip-2.0.Column)
```

 Releases a Column to the TooltipManager's ColumnHeap.

## ReleaseRow


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseRow(row: LibQTip-2.0.Row)
```

 Releases a Row to the TooltipManager's RowHeap.

## ReleaseTimer


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseTimer(timerFrame: LibQTip-2.0.Timer)
```

 Releases a Timer to the TooltipManager's TimerHeap.

## ReleaseTooltip


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseTooltip(tooltip: LibQTip-2.0.Tooltip)
```

 Releases a Tooltip to the TooltipManager's TooltipHeap.

## RowHeap


```lua
LibQTip-2.0.Row[]
```

## RowMetatable


```lua
table<"__index", LibQTip-2.0.Row>
```

## RowPrototype


```lua
LibQTip-2.0.Row
```

## SetTooltipSize


```lua
(method) LibQTip-2.0.TooltipManager:SetTooltipSize(tooltip: LibQTip-2.0.Tooltip, width: number, height: number)
```

 Sets the Tooltip's width and height.

@*param* `width` — Width, in pixels.

@*param* `height` — Height, in pixels.

## TableHeap


```lua
table[]
```

## TimerHeap


```lua
LibQTip-2.0.Timer[]
```

## TooltipHeap


```lua
LibQTip-2.0.Tooltip[]
```

## TooltipMetatable


```lua
table<"__index", LibQTip-2.0.Tooltip>
```

## TooltipPrototype


```lua
LibQTip-2.0.Tooltip
```

