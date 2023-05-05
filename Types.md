# LibQTip-2.0

## Acquire

```lua
(method) LibQTip-2.0:Acquire(key: string, numColumns?: number, ...JustifyH)
  -> LibQTip-2.0.Tooltip
```

Create or retrieve the Tooltip with the given key.

If additional arguments are passed, they are passed to :SetColumnLayout for the acquired Tooltip.

@_param_ `key` — The Tooltip key. Any value that can be used as a table key is accepted though you should try to provide unique keys to avoid conflicts.<br>Numbers and booleans should be avoided and strings should be carefully chosen to avoid namespace clashes - no "MyTooltip" - you have been warned!

@_param_ `numColumns` — Minimum number of columns

@_param_ `...` — Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

Example Tooltip with 5 columns justified as left, center, left, left, left:

local tooltip = LibStub('LibQTip-2.0'):Acquire('MyFooBarTooltip', 5, "LEFT", "CENTER")

```lua
...(param):
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## CellMetatable

```lua
table<"__index", LibQTip-2.0.Cell>
```

## CellPrototype

```lua
LibQTip-2.0.Cell
```

## CellProviderMetatable

```lua
table<"__index", LibQTip-2.0.CellProvider>
```

## CellProviderPrototype

```lua
LibQTip-2.0.CellProvider
```

## CreateCellProvider

```lua
(method) LibQTip-2.0:CreateCellProvider(templateCellProvider?: LibQTip-2.0.CellProvider)
  -> newCellProvider: LibQTip-2.0.CellProvider
  2. newCellPrototype: LibQTip-2.0.Cell
  3. baseCellPrototype: LibQTip-2.0.Cell
```

Convenience method to create a new cell provider.

Although one can use anything that matches the CellProvider and Cell interfaces, this method provides an easy way to create new providers.

@_param_ `templateCellProvider` — An existing provider used as a template for the new provider.

@_return_ `newCellProvider` — The new CellProvider.

@_return_ `newCellPrototype` — The prototype of the new cell. It must be extended with the mandatory :Initialize() and :Setup() methods.

@_return_ `baseCellPrototype` — The prototype of baseProvider cells. It may be used to call base cell methods.

## DefaultCellPrototype

```lua
LibQTip-2.0.Cell
```

## DefaultCellProvider

```lua
LibQTip-2.0.CellProvider
```

## FrameMetatable

```lua
table<"__index", Frame>
```

## IsAcquired

```lua
(method) LibQTip-2.0:IsAcquired(key: string)
  -> boolean
```

Check if a Tooltip has been acquired with the specified key.

@_param_ `key` — - The tooltip key.

## IterateTooltips

```lua
(method) LibQTip-2.0:IterateTooltips()
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. table<string, LibQTip-2.0.Tooltip|nil>
```

Return an iterator on the acquired Tooltips.

## Release

```lua
(method) LibQTip-2.0:Release(tooltip: LibQTip-2.0.Tooltip)
```

Return an acquired Tooltip to the heap. The Tooltip is cleared and hidden.

@_param_ `tooltip` — The Tooltip to release. Any invalid values are silently ignored.

## ScriptManager

```lua
LibQTip-2.0.ScriptManager
```

## TooltipManager

```lua
LibQTip-2.0.TooltipManager
```

## Version

```lua
table
```

---

# LibQTip-2.0.Cell

## CellProvider

```lua
LibQTip-2.0.CellProvider
```

## ColSpan

```lua
integer
```

The number of columns the cell will span. Defaults to 1.

## ColumnIndex

```lua
integer
```

## FontString

```lua
FontString
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_FontString)

## GetContentHeight

```lua
(method) LibQTip-2.0.Cell:GetContentHeight()
  -> height: number
```

## GetPosition

```lua
(method) LibQTip-2.0.Cell:GetPosition()
  -> lineIndex: number
  2. columnIndex: number
```

Returns the Cell's position within the containing Tooltip.

@_return_ `lineIndex` — The Line index of Cell.

@_return_ `columnIndex` — The Column index of Cell.

## GetSize

```lua
(method) LibQTip-2.0.Cell:GetSize()
  -> width: number
  2. height: number
```

Returns the size of the Cell.

@_return_ `width` — The width of the Cell.

@_return_ `height` — The height of the Cell.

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

@_return_ `r` — Red color value of the Cell's text.

@_return_ `g` — Green color value of the Cell's text.

@_return_ `b` — Blue color value of the Cell's text.

@_return_ `a` — Alpha level of the Cell's text.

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

## LineIndex

```lua
integer
```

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

## SetColSpan

```lua
(method) LibQTip-2.0.Cell:SetColSpan(size: integer)
  -> cell: LibQTip-2.0.Cell
```

Sets the number of Columns the Cell will span. Defaults to 1.

@_param_ `size` — The number of Columns the Cell will span. Providing a negative or zero size will count back from the rightmost Column and update the ColSpan to its effective value.

## SetColor

```lua
(method) LibQTip-2.0.Cell:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

Sets the background color for the Cell.

@_param_ `r` — Red color value of the Cell. Defaults to the Tooltip's current red value.

@_param_ `g` — Green color value of the Cell. Defaults to the Tooltip's current green value.

@_param_ `b` — Blue color value of the Cell. Defaults to the Tooltip's current blue value.

@_param_ `a` — Alpha level of the Cell. Defaults to 1.

## SetFont

```lua
(method) LibQTip-2.0.Cell:SetFont(font?: Font|FontObject)
  -> cell: LibQTip-2.0.Cell
```

@_param_ `font` — The rendering font. Defaults to regular or header font, depending on the cell's designation.

```lua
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
```

## SetJustifyH

```lua
(method) LibQTip-2.0.Cell:SetJustifyH(horizontalJustification: JustifyH)
  -> cell: LibQTip-2.0.Cell
```

@_param_ `horizontalJustification` — Cell-specific justification to use.

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## SetLeftPadding

```lua
(method) LibQTip-2.0.Cell:SetLeftPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

## SetMaxWidth

```lua
(method) LibQTip-2.0.Cell:SetMaxWidth(maxWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

## SetMinWidth

```lua
(method) LibQTip-2.0.Cell:SetMinWidth(minWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

## SetRightPadding

```lua
(method) LibQTip-2.0.Cell:SetRightPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

## SetScript

```lua
(method) LibQTip-2.0.Cell:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: unknown)
  -> cell: LibQTip-2.0.Cell
```

Assigns a script to the Cell.

@_param_ `scriptType` — The ScriptType to assign to the Cell.

@_param_ `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@_param_ `arg` — Data to be passed to the script function.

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

@_param_ `text` — The text to display in the Cell.

## SetTextColor

```lua
(method) LibQTip-2.0.Cell:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

Sets the text color for the Cell.

@_param_ `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@_param_ `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@_param_ `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@_param_ `a` — Alpha level of the Cell's text. Defaults to 1.

## Tooltip

```lua
LibQTip-2.0.Tooltip
```

---

# LibQTip-2.0.CellProvider

## AcquireCell

```lua
(method) LibQTip-2.0.CellProvider:AcquireCell()
  -> cell: LibQTip-2.0.Cell
```

Acquire a new cell to be displayed in the Tooltip.

LibQTip manages parent, framelevel, anchors, visibility and size of the Cell.

@_return_ `cell` — The acquired cell.

## CellHeap

```lua
LibQTip-2.0.Cell[]
```

## CellMetatable

```lua
table<"__index", LibQTip-2.0.Cell>
```

## CellPrototype

```lua
LibQTip-2.0.Cell
```

## Cells

```lua
table<LibQTip-2.0.Cell, true|nil>
```

## GetCellPrototype

```lua
(method) LibQTip-2.0.CellProvider:GetCellPrototype()
  -> cellPrototype: LibQTip-2.0.Cell
  2. cellMetatable: LibQTip-2.0.Cell
```

Return the prototype and metatable used to create new Cells.

@_return_ `cellPrototype` — The prototype on which Cells are based.

@_return_ `cellMetatable` — The metatable used to create a new Cell.

## IterateCells

```lua
(method) LibQTip-2.0.CellProvider:IterateCells()
  -> fun(tooltip: table<LibQTip-2.0.Cell, true|nil>, index?: LibQTip-2.0.Cell):LibQTip-2.0.Cell, true|nil
  2. table<LibQTip-2.0.Cell, true|nil>
```

Return an iterator on currently acquired Cells.

## ReleaseCell

```lua
(method) LibQTip-2.0.CellProvider:ReleaseCell(cell: LibQTip-2.0.Cell)
```

Release a Cell that LibQTip is no longer using. The Cell has already been hidden, unanchored and orphaned by LibQTip.

@_param_ `cell` — The Cell to release.

---

# LibQTip-2.0.Column

## Cells

```lua
LibQTip-2.0.Cell[]
```

Cells indexed by Line.

## GetCell

```lua
(method) LibQTip-2.0.Column:GetCell(lineIndex: integer, cellProvider?: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

@_param_ `lineIndex` — Line index of the Cell.

@_param_ `cellProvider` — CellProvider to use instead of the default one. Defaults to LibQTip.DefaultCellProvider.

## HorizontalJustification

```lua
JustifyH
```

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

@_param_ `r` — Red color value of the Column. Defaults to the Tooltip's current red value.

@_param_ `g` — Green color value of the Column. Defaults to the Tooltip's current green value.

@_param_ `b` — Blue color value of the Column. Defaults to the Tooltip's current blue value.

@_param_ `a` — Alpha level of the Column. Defaults to 1.

## SetScript

```lua
(method) LibQTip-2.0.Column:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: unknown)
  -> column: LibQTip-2.0.Column
```

@_param_ `scriptType` — The ScriptType to assign to the Column.

@_param_ `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@_param_ `arg` — Data to be passed to the script function.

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

@_param_ `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@_param_ `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@_param_ `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@_param_ `a` — Alpha level of the Cell's text. Defaults to 1.

## Tooltip

```lua
LibQTip-2.0.Tooltip
```

## Width

```lua
number
```

---

# LibQTip-2.0.Line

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
(method) LibQTip-2.0.Line:GetCell(columnIndex: integer, cellProvider?: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

@_param_ `columnIndex` — Column index of the Cell.

@_param_ `cellProvider` — The CellProvider to use. Defaults to the Cell's Tooltip's default CellProvider.

## Height

```lua
number
```

Height, in pixels.

## Index

```lua
integer
```

The Line's index on its Tooltip

## IsHeader

```lua
true
```

Determines whether the Tooltip's normal or header Font should be used for Cells in this Line.

## SetColor

```lua
(method) LibQTip-2.0.Line:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Line
```

Sets the background color for the Line.

@_param_ `r` — Red color value of the Line. Defaults to the Tooltip's current red value.

@_param_ `g` — Green color value of the Line. Defaults to the Tooltip's current green value.

@_param_ `b` — Blue color value of the Line. Defaults to the Tooltip's current blue value.

@_param_ `a` — Alpha level of the Line. Defaults to 1.

## SetScript

```lua
(method) LibQTip-2.0.Line:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: string)
  -> LibQTip-2.0.Line
```

Assigns a script to the Line.

@_param_ `scriptType` — The column ScriptType.

@_param_ `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@_param_ `arg` — Data to be passed to the script handler.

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
(method) LibQTip-2.0.Line:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Line
```

Sets the text color for every Cell in the Line.

@_param_ `r` — Red color value of the Line's text. Defaults to the red value of the Tooltip's default Font.

@_param_ `g` — Green color value of the Line's text. Defaults to the green value of the Tooltip's default Font.

@_param_ `b` — Blue color value of the Line's text. Defaults to the blue value of the Tooltip's default Font.

@_param_ `a` — Alpha level of the Line's text. Defaults to 1.

## Tooltip

```lua
LibQTip-2.0.Tooltip
```

---

# LibQTip-2.0.ReleaseHandler

```lua
fun(frame: Frame, delay: number)
```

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
(method) LibQTip-2.0.ScriptManager:RawSetScript(frame: LibQTip-2.0.ScriptFrame, scriptType: ScriptFrame, handler?: function)
```

```lua
scriptType:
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
```

## SetScript

```lua
(method) LibQTip-2.0.ScriptManager:SetScript(frame: LibQTip-2.0.ScriptFrame, scriptType: LibQTip-2.0.ScriptType, handler?: fun(arg: any, ...any), ...unknown)
```

@_param_ `...` — Data to be passed to the script function.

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

@_param_ `horizontalJustification` — The horizontal justification of Cells in this Column ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## AddHeader

```lua
(method) LibQTip-2.0.Tooltip:AddHeader(...string)
  -> line: LibQTip-2.0.Line
```

Add a new header Line at the bottom of the Tooltip.

Provided values are displayed on the Line using the header Font. Nil values are ignored.

If the number of values is greater than the number of Columns, an error is raised.

@_param_ `...` — Value to be displayed in each Column of the Line.

## AddLine

```lua
(method) LibQTip-2.0.Tooltip:AddLine(...string)
  -> line: LibQTip-2.0.Line
```

Add a new Line at the bottom of the Tooltip.

Provided values are displayed on the Line with the regular Font. Nil values are ignored.

If the number of values is greater than the number of Columns, an error is raised.

@_param_ `...` — Value to be displayed in each Column of the Line.

## AddSeparator

```lua
(method) LibQTip-2.0.Tooltip:AddSeparator(height?: number, r?: number, g?: number, b?: number, a?: number)
  -> line: LibQTip-2.0.Line
```

Adds a graphical separator Line at the bottom of the Tooltip.

@_param_ `height` — Height, in pixels, of the separator. Defaults to 1.

@_param_ `r` — Red color value of the separator. Defaults to NORMAL_FONT_COLOR.r

@_param_ `g` — Green color value of the separator. Defaults to NORMAL_FONT_COLOR.g

@_param_ `b` — Blue color value of the separator. Defaults to NORMAL_FONT_COLOR.b

@_param_ `a` — Alpha level of the separator. Defaults to 1.

## AutoHideTimerFrame

```lua
(LibQTip-2.0.Timer)?
```

## CellProvider

```lua
LibQTip-2.0.CellProvider
```

## Clear

```lua
(method) LibQTip-2.0.Tooltip:Clear()
  -> LibQTip-2.0.Tooltip
```

Reset the contents of the Tootip. The Column layout is preserved but all Lines are removed.

## ColSpanWidths

```lua
table<string, number|nil>
```

## Columns

```lua
(LibQTip-2.0.Column|nil)[]
```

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

Return the Font used for regular lines.

## GetDefaultHeaderFont

```lua
(method) LibQTip-2.0.Tooltip:GetDefaultHeaderFont()
  -> Font
```

Return the Font used for header lines.

## GetLine

```lua
(method) LibQTip-2.0.Tooltip:GetLine(lineIndex: integer)
  -> LibQTip-2.0.Line
```

Returns the Line at the given index.

## GetLineCount

```lua
(method) LibQTip-2.0.Tooltip:GetLineCount()
  -> lineCount: number
```

Returns the total number of Lines on the Tooltip.

## HeaderFont

```lua
Font
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)

## Height

```lua
number
```

## HighlightFrame

```lua
Frame
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Frame)

## HighlightTexture

```lua
Texture
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Texture)

## HookScript

```lua
(method) LibQTip-2.0.Tooltip:HookScript()
```

Disallow the use of the HookScript method to avoid one AddOn breaking all others.

## HorizontalCellMargin

```lua
number
```

## IsAcquiredBy

```lua
(method) LibQTip-2.0.Tooltip:IsAcquiredBy(key: string)
  -> boolean
```

Determine whether or not the Tooltip has been acquired by the specified key.

@_param_ `key` — The key to check.

## Key

```lua
string
```

## Lines

```lua
(LibQTip-2.0.Line|nil)[]
```

## RegularFont

```lua
Font
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)

## Release

```lua
(method) LibQTip-2.0.Tooltip:Release()
```

Convenience wrapper on LibQTip to release the Tooltip.

## Scripts

```lua
table<LibQTip-2.0.ScriptType, true|nil>?
```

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
(method) LibQTip-2.0.Tooltip:SetAutoHideDelay(delay?: number, alternateFrame?: Frame, releaseHandler?: LibQTip-2.0.ReleaseHandler)
  -> LibQTip-2.0.Tooltip
```

Sets the length of time in which the mouse pointer can be outside of the Tooltip, or an alternate Frame, before the Tooltip is automatically hidden and then released.

@_param_ `delay` — Whole or fractional seconds.

@_param_ `alternateFrame` — If specified, the Tooltip will not be automatically hidden while the mouse pointer is over it.

@_param_ `releaseHandler` — Called when the Tooltip is released. Generally used to clean up a reference an AddOn has to the Tooltip, since another AddOn can subsequently acquire it.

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

This method can only be used before Lines have been added.

@_param_ `size` — The desired margin size. Must be a positive number or zero.

## SetCellMarginV

```lua
(method) LibQTip-2.0.Tooltip:SetCellMarginV(size: integer)
  -> LibQTip-2.0.Tooltip
```

Sets the vertical margin size of all cells within the Tooltip.

This method can only be used before Lines have been added.

@_param_ `size` — The desired margin size. Must be a positive number or zero.

## SetColumnLayout

```lua
(method) LibQTip-2.0.Tooltip:SetColumnLayout(columnCount: number, ...JustifyH)
  -> LibQTip-2.0.Tooltip
```

Ensure the Tooltip has at least the passed number of Columns.

The justification of existing Columns is reset to any passed values, or to "LEFT" if none are provided.

@_param_ `columnCount` — Minimum number of columns

@_param_ `...` — Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

Example Tooltip with 5 columns justified as left, center, left, left, left:

tooltip:SetColumnLayout(5, "LEFT", "CENTER")

```lua
...(param):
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

@_param_ `cellProvider` — The new default CellProvider.

## SetDefaultFont

```lua
(method) LibQTip-2.0.Tooltip:SetDefaultFont(font: Font|FontObject)
  -> LibQTip-2.0.Tooltip
```

Define the Font used when adding new Lines.

@_param_ `font` — The new default font.

```lua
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
```

## SetDefaultHeaderFont

```lua
(method) LibQTip-2.0.Tooltip:SetDefaultHeaderFont(font: Font|FontObject)
  -> LibQTip-2.0.Tooltip
```

Define the Font used when adding new header Lines.

@_param_ `font` — The new default font.

```lua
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
```

## SetHighlightTexCoord

```lua
(method) LibQTip-2.0.Tooltip:SetHighlightTexCoord(...number)
  -> LibQTip-2.0.Tooltip
```

Works identically to the default UI's texture:SetTexCoord() API, for the Tooltip's highlight Texture.

@_param_ `...` — Arguments to pass to texture:SetTexCoord()

## SetHighlightTexture

```lua
(method) LibQTip-2.0.Tooltip:SetHighlightTexture(...string)
  -> LibQTip-2.0.Tooltip
```

Sets the Texture of the highlight when mousing over a Line or Cell that has a script assigned to it.

Works identically to the default UI's texture:SetTexture() API.

@_param_ `...` — Arguments to pass to texture:SetTexture()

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

@_param_ `step` — The new step size.

## Slider

```lua
LibQTip-2.0.Slider
```

## SmartAnchorTo

```lua
(method) LibQTip-2.0.Tooltip:SmartAnchorTo(frame: Frame)
  -> LibQTip-2.0.Tooltip
```

Anchor the Tooltip to the given Frame, ensuring that it is always on screen.

@_param_ `frame` — The Frame that will serve as the Tooltip anchor.

## Tooltip

```lua
LibQTip-2.0.Tooltip
```

## UpdateScrolling

```lua
(method) LibQTip-2.0.Tooltip:UpdateScrolling(maxHeight?: number)
  -> LibQTip-2.0.Tooltip
```

Resizes the Tooltip to fit the screen and show a scrollbar if needed.

@_param_ `maxHeight` — Maximum Tooltip height, in pixels.

## VerticalCellMargin

```lua
number
```

## Width

```lua
number
```

---

# LibQTip-2.0.TooltipManager

## AcquireCell

```lua
(method) LibQTip-2.0.TooltipManager:AcquireCell(tooltip: LibQTip-2.0.Tooltip, line: LibQTip-2.0.Line, column: LibQTip-2.0.Column, cellProvider: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

Returns a Cell for the given Tooltip from the given CellProvider.

@_param_ `line` — Line index of the Cell.

@_param_ `column` — Column index of the Cell.

## AcquireColumn

```lua
(method) LibQTip-2.0.TooltipManager:AcquireColumn(tooltip: LibQTip-2.0.Tooltip, columnIndex: integer, horizontalJustification: JustifyH)
  -> LibQTip-2.0.Column
```

Returns a Column at the given index for the given Tooltip.

@_param_ `tooltip` — The tooltip for which the Column is being acquired

@_param_ `columnIndex` — Column number to set.

@_param_ `horizontalJustification` — The horizontal justification of cells in this column ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## AcquireLine

```lua
(method) LibQTip-2.0.TooltipManager:AcquireLine(tooltip: LibQTip-2.0.Tooltip, lineIndex: integer)
  -> LibQTip-2.0.Line
```

Returns a Line at the given index for the given Tooltip.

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

Sets the widths of Cells and heights of Lines within the Tooltip, based on Cell contents.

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

## LineHeap

```lua
LibQTip-2.0.Line[]
```

## LineMetatable

```lua
table<"__index", LibQTip-2.0.Line>
```

## LinePrototype

```lua
LibQTip-2.0.Line
```

## OnReleaseHandlers

```lua
table<LibQTip-2.0.Tooltip, LibQTip-2.0.ReleaseHandler>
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

## ReleaseLine

```lua
(method) LibQTip-2.0.TooltipManager:ReleaseLine(line: LibQTip-2.0.Line)
```

Releases a LineHeap to the TooltipManager's LineHeap.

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

## SetTooltipSize

```lua
(method) LibQTip-2.0.TooltipManager:SetTooltipSize(tooltip: LibQTip-2.0.Tooltip, width: number, height: number)
```

Sets the Tooltip's width and height.

@_param_ `width` — Width, in pixels.

@_param_ `height` — Height, in pixels.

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
