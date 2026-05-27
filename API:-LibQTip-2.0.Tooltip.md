Inherits: TooltipBackdropTemplate, Frame, TooltipBackdropTemplateMixin, Region, ScriptRegion, Object, FrameScriptObject, ScriptRegionResizing, AnimatableObject, ScriptObject

## Fields

| Name | Type | Description |
|------|------|-------------|
| AutoHideTimerFrame | `LibQTip-2.0.Timer?` | Allocated when :SetAutoHideDelay is used. |
| ColSpanWidths | `table<string, number?>` | Widths of ColSpans, keyed by index range. |
| Columns | `LibQTip-2.0.Column?[]` | Columns allocated to the Tooltip. |
| DefaultCellProvider | `LibQTip-2.0.CellProvider` | The default CellProvider to use for Cells allocated to the Tooltip. |
| DefaultFont | `Font` | The default font used for Rows. |
| DefaultHeadingFont | `Font` | The default font used for heading Rows. |
| Height | `number` | Height, in pixels. |
| HighlightFrame | `Frame` | The Frame for the HighlightTexture. Used for mouse-enabled Scripts. |
| HighlightTexture | `Texture` | The texture used for Frames with mouse-enabled Scripts set on them. |
| HorizontalCellMargin | `number` | Horizontal Cell margin, in pixels. |
| Key | `string` | The key used to acquire the Tooltip. |
| MaxHeight | `number?` | The maximum Tooltip height, in pixels. Contents larger than this value will be scrollable. |
| Rows | `LibQTip-2.0.Row?[]` | Rows allocated to the Tooltip. |
| Scripts | `table<"OnEnter" \| "OnLeave" \| "OnMouseDown" \| "OnMouseUp" \| "OnReceiveDrag", true?>?` | Currently-set Scripts on the Tooltip. |
| ScrollChild | `Frame` |  |
| ScrollFrame | `ScrollFrame` |  |
| ScrollStep | `number` |  |
| Slider | `LibQTip-2.0.Slider` | The Slider used to control scrolling within the Tooltip. |
| VerticalCellMargin | `number` | Vertical Cell margin, in pixels. |
| Width | `number` | Width, in pixels. |

## Methods

### AddColumn

```lua
function LibQTip-2.0.Tooltip:AddColumn(horizontalJustification)
  -> LibQTip-2.0.Column
```

Add a new Column to the right of the Tooltip.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `horizontalJustification` | `JustifyHorizontal` | The horizontal justification of Cells in this Column ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT". |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Column` |  |

### AddHeadingRow

```lua
function LibQTip-2.0.Tooltip:AddHeadingRow(...)
  -> LibQTip-2.0.Row
```

Add a new heading Row at the bottom of the Tooltip.
Provided values are displayed on the Row using the DefaultHeadingFont. Nil values are ignored.
If the number of values is greater than the number of Columns, an error is raised.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `...` | `string` | Value to be displayed in each Column of the Row. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `row` | `LibQTip-2.0.Row` |  |

### AddRow

```lua
function LibQTip-2.0.Tooltip:AddRow(...)
  -> LibQTip-2.0.Row
```

Add a new Row at the bottom of the Tooltip.
Provided values are displayed on the Row with the regular Font. Nil values are ignored.
If the number of values is greater than the number of Columns, an error is raised.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `...` | `string` | Value to be displayed in each Column of the Row. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `row` | `LibQTip-2.0.Row` |  |

### AddSeparator

```lua
function LibQTip-2.0.Tooltip:AddSeparator(height, r, g, b, a)
  -> LibQTip-2.0.Row
```

Adds a graphical separator Row at the bottom of the Tooltip.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `height` | `number` | Height, in pixels, of the separator. Defaults to 1. |
| `r` | `number` | Red color value of the separator. Defaults to NORMAL_FONT_COLOR.r |
| `g` | `number` | Green color value of the separator. Defaults to NORMAL_FONT_COLOR.g |
| `b` | `number` | Blue color value of the separator. Defaults to NORMAL_FONT_COLOR.b |
| `a` | `number` | Alpha level of the separator. Defaults to 1. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `row` | `LibQTip-2.0.Row` |  |

### Clear

```lua
function LibQTip-2.0.Tooltip:Clear()
  -> LibQTip-2.0.Tooltip
```

Reset the contents of the Tootip. The Column layout is preserved but all Rows are removed.

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### GetColumn

```lua
function LibQTip-2.0.Tooltip:GetColumn(columnIndex)
  -> LibQTip-2.0.Column
```

Returns the Column at the given index.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `columnIndex` | `integer` |  |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Column` |  |

### GetColumnCount

```lua
function LibQTip-2.0.Tooltip:GetColumnCount()
  -> number
```

Returns the total number of Columns on the Tooltip.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `columnCount` | `number` |  |

### GetDefaultCellProvider

```lua
function LibQTip-2.0.Tooltip:GetDefaultCellProvider()
  -> LibQTip-2.0.CellProvider
```

Returns the CellProvider used for Cell functionality.

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.CellProvider` |  |

### GetDefaultFont

```lua
function LibQTip-2.0.Tooltip:GetDefaultFont()
  -> Font
```

Return the Font used for regular Rows.

**Returns:**

| Type | Description |
|------|-------------|
| `Font` |  |

### GetDefaultHeadingFont

```lua
function LibQTip-2.0.Tooltip:GetDefaultHeadingFont()
  -> Font
```

Return the Tooltip's DefaultHeadingFont used for heading Rows.

**Returns:**

| Type | Description |
|------|-------------|
| `Font` |  |

### GetHighlightTexCoord

```lua
function LibQTip-2.0.Tooltip:GetHighlightTexCoord()
  -> number, number, number, number, number, number, number, number
```

Works identically to the default UI's texture:GetTexCoord() API, for the Tooltip's highlight Texture.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `ULx` | `number` |  |
| `ULy` | `number` |  |
| `LLx` | `number` |  |
| `LLy` | `number` |  |
| `URx` | `number` |  |
| `URy` | `number` |  |
| `LRx` | `number` |  |
| `LRy` | `number` |  |

### GetHighlightTexture

```lua
function LibQTip-2.0.Tooltip:GetHighlightTexture()
  -> ...any
```

Returns the Tooltip's highlight Texture.

**Returns:**

| Type | Description |
|------|-------------|
| `...any` |  |

### GetRow

```lua
function LibQTip-2.0.Tooltip:GetRow(rowIndex)
  -> LibQTip-2.0.Row
```

Returns the Row at the given index.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `rowIndex` | `integer` |  |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Row` |  |

### GetRowCount

```lua
function LibQTip-2.0.Tooltip:GetRowCount()
  -> number
```

Returns the total number of Rows on the Tooltip.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `rowCount` | `number` |  |

### GetScrollStep

```lua
function LibQTip-2.0.Tooltip:GetScrollStep()
  -> number
```

Returns the step size for the Tooltip's scroll bar.

**Returns:**

| Type | Description |
|------|-------------|
| `number` |  |

### HookScript

```lua
function LibQTip-2.0.Tooltip:HookScript()
```

Disallow the use of the HookScript method to avoid one AddOn breaking all others.

### IsAcquiredBy

```lua
function LibQTip-2.0.Tooltip:IsAcquiredBy(key)
  -> boolean
```

Determine whether or not the Tooltip has been acquired by the specified key.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `key` | `string` | The key to check. |

**Returns:**

| Type | Description |
|------|-------------|
| `boolean` |  |

### Release

```lua
function LibQTip-2.0.Tooltip:Release()
```

Convenience wrapper on LibQTip to release the Tooltip.

### SetAutoHideDelay

```lua
function LibQTip-2.0.Tooltip:SetAutoHideDelay(delay, alternateFrame)
  -> LibQTip-2.0.Tooltip
```

Sets the length of time in which the mouse pointer can be outside of the Tooltip, or an alternate Frame, before the Tooltip is automatically hidden and then released.
Usage:
:SetAutoHideDelay(0.25) => hides after 0.25sec outside of the tooltip
:SetAutoHideDelay(0.25, someFrame) => hides after 0.25sec outside of both the tooltip and someFrame
:SetAutoHideDelay() => disable auto-hiding (default)

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `delay` | `number` | Whole or fractional seconds. |
| `alternateFrame` | `Frame` | If specified, the Tooltip will not be automatically hidden while the mouse pointer is over it. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetCellMarginH

```lua
function LibQTip-2.0.Tooltip:SetCellMarginH(size)
  -> LibQTip-2.0.Tooltip
```

Sets the horizontal margin size of all Cells within the Tooltip.
This method can only be used before Rows have been added.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `size` | `integer` | The desired margin size. Must be a positive number or zero. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetCellMarginV

```lua
function LibQTip-2.0.Tooltip:SetCellMarginV(size)
  -> LibQTip-2.0.Tooltip
```

Sets the vertical margin size of all Cells within the Tooltip.
This method can only be used before Rows have been added.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `size` | `integer` | The desired margin size. Must be a positive number or zero. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetColumnLayout

```lua
function LibQTip-2.0.Tooltip:SetColumnLayout(columnCount, ...)
  -> LibQTip-2.0.Tooltip
```

Ensure the Tooltip has at least the passed number of Columns.
The justification of existing Columns is reset to any passed values, or to "LEFT" if none are provided.
***
Example Tooltip with 5 columns justified as left, center, left, left, left:
``` lua
tooltip:SetColumnLayout(5, "LEFT", "CENTER")
```
***

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `columnCount` | `number` | Minimum number of columns |
| `...` | `JustifyHorizontal` | Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT". |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetDefaultCellProvider

```lua
function LibQTip-2.0.Tooltip:SetDefaultCellProvider(cellProvider)
  -> LibQTip-2.0.Tooltip
```

Define the CellProvider to be used for all Cell functionality.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `cellProvider` | `LibQTip-2.0.CellProvider` | The new default CellProvider. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetDefaultFont

```lua
function LibQTip-2.0.Tooltip:SetDefaultFont(font)
  -> LibQTip-2.0.Tooltip
```

Define the Font used when adding new Rows.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `font` | `FontObject \| Font` | The new default [Font](https://wowpedia.fandom.com/wiki/UIOBJECT_Font). |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetDefaultHeadingFont

```lua
function LibQTip-2.0.Tooltip:SetDefaultHeadingFont(font)
  -> LibQTip-2.0.Tooltip
```

Define the Font used when adding new heading Rows.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `font` | `FontObject \| Font` | The new default heading [Font](https://wowpedia.fandom.com/wiki/UIOBJECT_Font). |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetHighlightTexCoord

```lua
function LibQTip-2.0.Tooltip:SetHighlightTexCoord(...)
  -> LibQTip-2.0.Tooltip
```

Works identically to the default UI's texture:SetTexCoord() API, for the Tooltip's highlight Texture.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `...` | `number` | Arguments to pass to texture:SetTexCoord() |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetHighlightTexture

```lua
function LibQTip-2.0.Tooltip:SetHighlightTexture(filePath, horizontalWrap, verticalWrap, filterMode)
  -> LibQTip-2.0.Tooltip
```

Sets the Texture of the highlight when mousing over a Row or Cell that has a script assigned to it.
Works identically to the default UI's texture:SetTexture() API.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `filePath` | `string \| number` | Path to a texture (usually in Interface\\) or a FileDataID. |
| `horizontalWrap` | `WrapMode` | How to sample texture coordinates beyond the (0, 1) range horizontally. |
| `verticalWrap` | `string` | How to sample texture coordinates beyond the (0, 1) range vertically. |
| `filterMode` | `FilterMode` |  |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetMaxHeight

```lua
function LibQTip-2.0.Tooltip:SetMaxHeight(height)
  -> LibQTip-2.0.Tooltip
```

Sets the maximum Tooltip height, in pixels.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `height` | `number` | The maximum height to set. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetScript

```lua
function LibQTip-2.0.Tooltip:SetScript(scriptType, handler)
  -> LibQTip-2.0.Tooltip
```

Assigns a script to the Tooltip.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `scriptType` | `LibQTip-2.0.ScriptType \| "OnMouseWheel"` |  |
| `handler` | `fun(arg: any, ...)` |  |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SetScrollStep

```lua
function LibQTip-2.0.Tooltip:SetScrollStep(step)
  -> LibQTip-2.0.Tooltip
```

Set the step size for the scroll bar.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `step` | `number` | The new step size. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### SmartAnchorTo

```lua
function LibQTip-2.0.Tooltip:SmartAnchorTo(frame)
  -> LibQTip-2.0.Tooltip
```

Anchor the Tooltip to the given Frame, ensuring that it is always on screen.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `frame` | `Frame` | The Frame that will serve as the Tooltip anchor. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### UpdateLayout

```lua
function LibQTip-2.0.Tooltip:UpdateLayout()
  -> LibQTip-2.0.Tooltip
```

Resizes the Tooltip to fit the screen and show a scrollbar if needed.

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

