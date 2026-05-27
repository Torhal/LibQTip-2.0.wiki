Inherits: [LibQTip-2.0.ScriptFrame](LibQTip-2.0.ScriptFrame.md), BackdropTemplate, Frame, Region, ScriptRegion, Object, FrameScriptObject, ScriptRegionResizing, AnimatableObject, ScriptObject, BackdropTemplateMixin, ColorMixin

## Fields

| Name | Type | Description |
|------|------|-------------|
| CellProvider | `LibQTip-2.0.CellProvider` | The CellProvider responsible for Cells of this type. |
| ColSpan | `number` | The number of columns the cell will span. Defaults to 1. |
| ColumnIndex | `number` | The Column index of Cell. |
| FontString | `FontString` | The FontString used to set and display textual values on the Cell. |
| HorizontalJustification | `"LEFT" \| "RIGHT" \| "CENTER"` | Cell-specific justification to use ("CENTER", "LEFT" or "RIGHT"). Defaults to the justification of the Column where the Cell resides. |
| LeftPadding | `number` | Pixel padding on the left side of the Cell's value. Defaults to 0. |
| MaxWidth | `number?` | The maximum width (in pixels) of the Cell. If the Cell's value is textual and exceeds this width, it will wrap to a new line. Must not be less than the value of MinWidth. |
| MinWidth | `number?` | The minimum width (in pixels) of the Cell. Must not exceed the value of MaxWidth. |
| RightPadding | `number` | Pixel padding on the right side of the Cell's value. Defaults to 0. |
| RowIndex | `number` | The Row index of Cell. |
| Tooltip | `LibQTip-2.0.Tooltip` | The Tooltip this Cell belongs to. |

## Methods

### GetColSpan

```lua
function LibQTip-2.0.Cell:GetColSpan()
  -> any
```

Returns the ColSpan value of the Cell.

**Returns:**

| Type | Description |
|------|-------------|
| `any` |  |

### GetColor

```lua
function LibQTip-2.0.Cell:GetColor()
  -> number, number, number, number
```

Returns the RGBA numbers for the Cell.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `red` | `number` |  |
| `green` | `number` |  |
| `blue` | `number` |  |
| `alpha` | `number` |  |

### GetContentHeight

```lua
function LibQTip-2.0.Cell:GetContentHeight()
  -> number
```

Returns the height of the Cell's FontString.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `height` | `number` |  |

### GetFont

```lua
function LibQTip-2.0.Cell:GetFont()
  -> ...any
```

Returns the Cell's font path, height, and flags.

**Returns:**

| Type | Description |
|------|-------------|
| `...any` |  |

### GetFontObject

```lua
function LibQTip-2.0.Cell:GetFontObject()
  -> ...any
```

Returns the FontObject assigned to the Cell.

**Returns:**

| Type | Description |
|------|-------------|
| `...any` |  |

### GetJustifyH

```lua
function LibQTip-2.0.Cell:GetJustifyH()
  -> any
```

**Returns:**

| Type | Description |
|------|-------------|
| `any` |  |

### GetLeftPadding

```lua
function LibQTip-2.0.Cell:GetLeftPadding()
  -> any
```

Returns the left pixel padding of the Cell.

**Returns:**

| Type | Description |
|------|-------------|
| `any` |  |

### GetMaxWidth

```lua
function LibQTip-2.0.Cell:GetMaxWidth()
  -> number?
```

Returns the maximum width of the Cell.

**Returns:**

| Type | Description |
|------|-------------|
| `number?` |  |

### GetMinWidth

```lua
function LibQTip-2.0.Cell:GetMinWidth()
  -> number?
```

Returns the minimum width of the Cell.

**Returns:**

| Type | Description |
|------|-------------|
| `number?` |  |

### GetPosition

```lua
function LibQTip-2.0.Cell:GetPosition()
  -> number, number
```

Returns the Cell's position within the containing Tooltip.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `rowIndex` | `number` |  |
| `columnIndex` | `number` |  |

### GetRightPadding

```lua
function LibQTip-2.0.Cell:GetRightPadding()
  -> number
```

Returns the right pixel padding of the Cell.

**Returns:**

| Type | Description |
|------|-------------|
| `number` |  |

### GetSize

```lua
function LibQTip-2.0.Cell:GetSize()
  -> number, number
```

Returns the size of the Cell.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `width` | `number` |  |
| `height` | `number` |  |

### GetText

```lua
function LibQTip-2.0.Cell:GetText()
  -> string?
```

Returns the text of the Cell.

**Returns:**

| Type | Description |
|------|-------------|
| `string?` |  |

### GetTextColor

```lua
function LibQTip-2.0.Cell:GetTextColor()
  -> number, number, number, number
```

Returns the text color of the Cell.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `r` | `number` |  |
| `g` | `number` |  |
| `b` | `number` |  |
| `a` | `number` |  |

### OnContentChanged

```lua
function LibQTip-2.0.Cell:OnContentChanged()
```

Invoked when the Cell's content changes.

### OnCreation

```lua
function LibQTip-2.0.Cell:OnCreation()
```

Invoked on newly created Cells for initialization.

### OnRelease

```lua
function LibQTip-2.0.Cell:OnRelease()
```

Invoked when the Cell is released back to its CellProvider.

### SetColSpan

```lua
function LibQTip-2.0.Cell:SetColSpan(size)
  -> LibQTip-2.0.Cell
```

Sets the number of Columns the Cell will span. Defaults to 1.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `size` | `integer` | The number of Columns the Cell will span. Providing a negative or zero size will count back from the rightmost Column and update the ColSpan to its effective value. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetColor

```lua
function LibQTip-2.0.Cell:SetColor(r, g, b, a)
  -> LibQTip-2.0.Cell
```

Sets the background color for the Cell.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `r` | `number` | Red color value of the Cell. Defaults to the Tooltip's current red value. |
| `g` | `number` | Green color value of the Cell. Defaults to the Tooltip's current green value. |
| `b` | `number` | Blue color value of the Cell. Defaults to the Tooltip's current blue value. |
| `a` | `number` | Alpha level of the Cell. Defaults to 1. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetFont

```lua
function LibQTip-2.0.Cell:SetFont(path, height, flags)
  -> LibQTip-2.0.Cell
```

Sets the Cell's basic font properties.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `path` | `string` | Path to the font file. |
| `height` | `number` | Size in points. |
| `flags` | `string` | Any comma-delimited combination of OUTLINE, THICK and MONOCHROME; otherwise must be at least an empty string. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetFontObject

```lua
function LibQTip-2.0.Cell:SetFontObject(font)
  -> LibQTip-2.0.Cell
```

Sets the FontObject for the Cell's FontString.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `font` | `FontObject \| Font` | The rendering Font. Defaults to the Tooltip's DefaultFont or DefaultHeadingFont, depending on the Cell's designation. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetFormattedText

```lua
function LibQTip-2.0.Cell:SetFormattedText(format, ...)
  -> LibQTip-2.0.Cell
```

Sets the text displayed in the Cell using format specifiers.
***
Equivalent to:
``` lua
cell:SetText(string.format("format", value))
```
...but does not create a throwaway Lua string object, resulting in greater memory-usage efficiency.
***

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `format` | `string` | The format specifiers for the text to display in the Cell. |
| `...` | `unknown` | A list of values to be included in the formatted string. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetJustifyH

```lua
function LibQTip-2.0.Cell:SetJustifyH(horizontalJustification)
  -> LibQTip-2.0.Cell
```

Sets the horizontal justification of the Cell's FontString.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `horizontalJustification` | `JustifyHorizontal` | Cell-specific justification to use. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetLeftPadding

```lua
function LibQTip-2.0.Cell:SetLeftPadding(pixels)
  -> LibQTip-2.0.Cell
```

Sets the left pixel padding of the Cell.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `pixels` | `integer` |  |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetMaxWidth

```lua
function LibQTip-2.0.Cell:SetMaxWidth(maxWidth)
  -> LibQTip-2.0.Cell
```

Sets the maximum width of the Cell.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `maxWidth` | `integer` |  |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetMinWidth

```lua
function LibQTip-2.0.Cell:SetMinWidth(minWidth)
  -> LibQTip-2.0.Cell
```

Sets the minimum width of the Cell.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `minWidth` | `integer` |  |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetRightPadding

```lua
function LibQTip-2.0.Cell:SetRightPadding(pixels)
  -> LibQTip-2.0.Cell
```

Sets the right pixel padding of the Cell.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `pixels` | `integer` |  |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetScript

```lua
function LibQTip-2.0.Cell:SetScript(scriptType, handler, arg)
  -> LibQTip-2.0.Cell
```

Assigns a script to the Cell.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `scriptType` | `LibQTip-2.0.ScriptType` | The ScriptType to assign to the Cell. |
| `handler` | `fun(frame: Frame, ...)` | The function called when the script is run. Parameters conform to the given ScriptType. |
| `arg` | `unknown` | Data to be passed to the script function. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetText

```lua
function LibQTip-2.0.Cell:SetText(text)
  -> LibQTip-2.0.Cell
```

Sets the text displayed in the Cell.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | The text to display in the Cell. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### SetTextColor

```lua
function LibQTip-2.0.Cell:SetTextColor(r, g, b, a)
  -> LibQTip-2.0.Cell
```

Sets the text color for the Cell.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `r` | `number` | Red color value of the Cell's text. Defaults to the red value of the Cell's FontString. |
| `g` | `number` | Green color value of the Cell's text. Defaults to the green value of the Cell's FontString. |
| `b` | `number` | Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString. |
| `a` | `number` | Alpha level of the Cell's text. Defaults to 1. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

