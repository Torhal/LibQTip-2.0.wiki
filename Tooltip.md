# LibQTip-2.0.Tooltip Methods

## AddColumn

```lua
(method) LibQTip-2.0.Tooltip:AddColumn(horizontalJustification?: JustifyH)
  -> LibQTip-2.0.Column
```

Add a new column to the right of the tooltip.

@_param_ `horizontalJustification` — The horizontal justification of cells in this column ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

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

Add a new header line at the bottom of the tooltip.

Provided values are displayed on the line with the header font. Nil values are ignored. If the number of values is greater than the number of columns, an error is raised.

@_param_ `...` — Value to be displayed in each column of the line.

## AddLine

```lua
(method) LibQTip-2.0.Tooltip:AddLine(...string)
  -> line: LibQTip-2.0.Line
```

Add a new line at the bottom of the tooltip.
Provided values are displayed on the line with the regular font. Nil values are ignored. If the number of values is greater than the number of columns, an error is raised.

@_param_ `...` — Value to be displayed in each column of the line.

## AddSeparator

```lua
(method) LibQTip-2.0.Tooltip:AddSeparator(height?: number, r?: number, g?: number, b?: number, a?: number)
  -> line: LibQTip-2.0.Line
```

Adds a graphical separator line at the bottom of the tooltip.

@_param_ `height` — Height, in pixels, of the separator. Defaults to 1.

@_param_ `r` — Red color value of the separator. Defaults to NORMAL_FONT_COLOR.r

@_param_ `g` — Green color value of the separator. Defaults to NORMAL_FONT_COLOR.g

@_param_ `b` — Blue color value of the separator. Defaults to NORMAL_FONT_COLOR.b

@_param_ `a` — Alpha level of the separator. Defaults to 1.

## Clear

```lua
(method) LibQTip-2.0.Tooltip:Clear()
  -> LibQTip-2.0.Tooltip
```

Reset the contents of the tootip. The column layout is preserved but all lines are wiped.

## GetColumn

```lua
(method) LibQTip-2.0.Tooltip:GetColumn(columnIndex: integer)
  -> LibQTip-2.0.Column
```

## GetColumnCount

```lua
(method) LibQTip-2.0.Tooltip:GetColumnCount()
  -> columnCount: number
```

Returns the total number of columns of the tooltip.

@_return_ `columnCount` — The number of columns added using :SetColumnLayout or :AddColumn.

## GetDefaultCellProvider

```lua
(method) LibQTip-2.0.Tooltip:GetDefaultCellProvider()
  -> LibQTip-2.0.CellProvider
```

Return the CellProvider used for cell functionality.

## GetFont

```lua
(method) LibQTip-2.0.Tooltip:GetFont()
  -> Font
```

Return the font used for regular lines.

## GetHeaderFont

```lua
(method) LibQTip-2.0.Tooltip:GetHeaderFont()
  -> Font
```

Return the font used for header lines.

## GetLine

```lua
(method) LibQTip-2.0.Tooltip:GetLine(lineIndex: integer)
  -> LibQTip-2.0.Line
```

## GetLineCount

```lua
(method) LibQTip-2.0.Tooltip:GetLineCount()
  -> lineCount: number
```

Returns the total number of lines of the tooltip.

@_return_ `lineCount` — The number of lines added using :AddLine or :AddHeader.

## HookScript

```lua
(method) LibQTip-2.0.Tooltip:HookScript()
```

Disallow the use of the HookScript method to avoid one AddOn breaking all others.

## IsAcquiredBy

```lua
(method) LibQTip-2.0.Tooltip:IsAcquiredBy(key: string)
  -> boolean
```

Determine whether or not the tooltip has been acquired by the specified key.

@_param_ `key` — The key to check.

## Release

```lua
(method) LibQTip-2.0.Tooltip:Release()
```

Release the tooltip

## SetAutoHideDelay

```lua
(method) LibQTip-2.0.Tooltip:SetAutoHideDelay(delay?: number, alternateFrame?: Frame, releaseHandler?: LibQTip-2.0.ReleaseHandler)
  -> LibQTip-2.0.Tooltip
```

Sets the length of time in which the mouse pointer can be outside of the tooltip, or an alternate frame, before the tooltip is automatically hidden and then released.

@_param_ `delay` — Whole or fractional seconds.

@_param_ `alternateFrame` — If specified, the tooltip will not be automatically hidden while the mouse pointer is over it.

@_param_ `releaseHandler` — Called when the tooltip is released. Generally used to clean up a reference an AddOn has to the tooltip frame, since another AddOn can subsequently acquire it.

Usage:

:SetAutoHideDelay(0.25) => hides after 0.25sec outside of the tooltip

:SetAutoHideDelay(0.25, someFrame) => hides after 0.25sec outside of both the tooltip and someFrame

:SetAutoHideDelay() => disable auto-hiding (default)

## SetColumnLayout

```lua
(method) LibQTip-2.0.Tooltip:SetColumnLayout(columnCount: number, ...JustifyH)
  -> LibQTip-2.0.Tooltip
```

Ensure the tooltip has at least the passed number of columns, adding new columns if need be.

The justification of existing columns is reset to the passed values.

@_param_ `columnCount` — Minimum number of columns

@_param_ `...` — Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

Example tooltip with 5 columns justified as left, center, left, left, left:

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

Define the CellProvider to be used for all cell functionality.

@_param_ `cellProvider` — The new default CellProvider.

## SetFont

```lua
(method) LibQTip-2.0.Tooltip:SetFont(font: Font|FontObject)
  -> LibQTip-2.0.Tooltip
```

Define the font used when adding new lines.

@_param_ `font` — The new default font.

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)

## SetHeaderFont

```lua
(method) LibQTip-2.0.Tooltip:SetHeaderFont(font: Font|FontObject)
  -> LibQTip-2.0.Tooltip
```

Define the font used when adding new header lines.

@_param_ `font` — The new default font.

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)

## SetHighlightTexCoord

```lua
(method) LibQTip-2.0.Tooltip:SetHighlightTexCoord(...number)
  -> LibQTip-2.0.Tooltip
```

Works identically to the default UI's texture:SetTexCoord() API, for the tooltip's highlight texture.

@_param_ `...` — Arguments to pass to texture:SetTexCoord()

## SetHighlightTexture

```lua
(method) LibQTip-2.0.Tooltip:SetHighlightTexture(...string)
  -> LibQTip-2.0.Tooltip
```

Sets the texture of the highlight when mousing over a line or cell that has a script assigned to it.

Works identically to the default UI's texture:SetTexture() API.

@_param_ `...` — Arguments to pass to texture:SetTexture()

## SetHorizontalCellMargin

```lua
(method) LibQTip-2.0.Tooltip:SetHorizontalCellMargin(size: integer)
  -> LibQTip-2.0.Tooltip
```

Sets the horizontal margin size of all cells within the tooltip. This function can only be used before the tooltip has had lines set.

@_param_ `size` — The desired margin size. Must be a positive number or zero.

## SetScript

```lua
(method) LibQTip-2.0.Tooltip:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(arg: any, ...any))
  -> LibQTip-2.0.Tooltip
```

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnMouseWheel"
    | "OnReceiveDrag"
```

## SetScrollStep

```lua
(method) LibQTip-2.0.Tooltip:SetScrollStep(step: number)
  -> LibQTip-2.0.Tooltip
```

Set the step size for the scroll bar

@_param_ `step` — The new step size.

## SetVerticalCellMargin

```lua
(method) LibQTip-2.0.Tooltip:SetVerticalCellMargin(size: integer)
  -> LibQTip-2.0.Tooltip
```

Sets the vertical margin size of all cells within the tooltip. This function can only be used before the tooltip has had lines set.

@_param_ `size` — The desired margin size. Must be a positive number or zero.

## SmartAnchorTo

```lua
(method) LibQTip-2.0.Tooltip:SmartAnchorTo(frame: Frame)
  -> LibQTip-2.0.Tooltip
```

Smartly anchor the tooltip to the given frame and ensure that it is always on screen.

@_param_ `frame` — The frame that will serve as the tooltip anchor.

## UpdateScrolling

```lua
(method) LibQTip-2.0.Tooltip:UpdateScrolling(maxHeight?: number)
  -> LibQTip-2.0.Tooltip
```

Resizes the tooltip to fit the screen and show a scrollbar if needed.

@_param_ `maxHeight` — Maximum tooltip height in pixels.

# LibQTip-2.0.Tooltip Fields

## AutoHideTimerFrame

```lua
(LibQTip-2.0.Timer)?
```

## CellProvider

```lua
LibQTip-2.0.CellProvider
```

## ColSpanWidths

```lua
table<string, number|nil>
```

## Columns

```lua
(LibQTip-2.0.Column|nil)[]
```

## HeaderFont

```lua
Font
```

[Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)

## Height

```lua
number
```

## HorizontalCellMargin

```lua
number
```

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

## Slider

```lua
LibQTip-2.0.Slider
```

## VerticalCellMargin

```lua
number
```

## Width

```lua
number
```

