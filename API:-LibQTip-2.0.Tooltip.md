# Tooltip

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

## Clear

```lua
(method) LibQTip-2.0.Tooltip:Clear()
  -> LibQTip-2.0.Tooltip
```

Reset the contents of the Tootip. The Column layout is preserved but all Lines are removed.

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

Determine whether or not the Tooltip has been acquired by the specified key.

@_param_ `key` — The key to check.

## Release

```lua
(method) LibQTip-2.0.Tooltip:Release()
```

Convenience wrapper on LibQTip to release the Tooltip.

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

Sets the vertical margin size of all Cells within the Tooltip.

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

***

Example Tooltip with 5 columns justified as left, center, left, left, left:

```lua
tooltip:SetColumnLayout(5, "LEFT", "CENTER")
```
***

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

@_param_ `font` — The new default [Font](https://wowpedia.fandom.com/wiki/UIOBJECT_Font).


## SetDefaultHeaderFont

```lua
(method) LibQTip-2.0.Tooltip:SetDefaultHeaderFont(font: Font|FontObject)
  -> LibQTip-2.0.Tooltip
```

Define the Font used when adding new header Lines.

@_param_ `font` — The new default header [Font](https://wowpedia.fandom.com/wiki/UIOBJECT_Font).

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

## SmartAnchorTo

```lua
(method) LibQTip-2.0.Tooltip:SmartAnchorTo(frame: Frame)
  -> LibQTip-2.0.Tooltip
```

Anchor the Tooltip to the given Frame, ensuring that it is always on screen.

@_param_ `frame` — The Frame that will serve as the Tooltip anchor.

## UpdateScrolling

```lua
(method) LibQTip-2.0.Tooltip:UpdateScrolling(maxHeight?: number)
  -> LibQTip-2.0.Tooltip
```

Resizes the Tooltip to fit the screen and show a scrollbar if needed.

@_param_ `maxHeight` — Maximum Tooltip height, in pixels.

