Inherits: [LibQTip-2.0.ScriptFrame](LibQTip-2.0.ScriptFrame.md), BackdropTemplate, Frame, Region, ScriptRegion, Object, FrameScriptObject, ScriptRegionResizing, AnimatableObject, ScriptObject, BackdropTemplateMixin

## Fields

| Name | Type | Description |
|------|------|-------------|
| Cells | `LibQTip-2.0.Cell[]?` | Cells indexed by Column. |
| ColSpanCells | `true?[]` | A value of true means the Column index is part of a ColSpan. |
| Height | `number` | Height, in pixels. |
| Index | `number` | The Row's index on its Tooltip |
| IsHeading | `true?` | Determines whether the Tooltip's DefaultFont or DefaultHeadingFont should be used for Cells in this Row. |
| Tooltip | `LibQTip-2.0.Tooltip` | The Row's Tooltip. |

## Methods

### GetCell

```lua
function LibQTip-2.0.Row:GetCell(columnIndex, cellProvider)
  -> LibQTip-2.0.Cell
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `columnIndex` | `integer` | Column index of the Cell. |
| `cellProvider` | `LibQTip-2.0.CellProvider` | The CellProvider to use. Defaults to the Cell's Tooltip's default CellProvider. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Cell` |  |

### GetColor

```lua
function LibQTip-2.0.Row:GetColor()
  -> number, number, number, number
```

Returns the RGBA numbers for the Row.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `red` | `number` |  |
| `green` | `number` |  |
| `blue` | `number` |  |
| `alpha` | `number` |  |

### SetColor

```lua
function LibQTip-2.0.Row:SetColor(r, g, b, a)
  -> LibQTip-2.0.Row
```

Sets the background color for the Row.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `r` | `number` | Red color value of the Row. Defaults to the Tooltip's current red value. |
| `g` | `number` | Green color value of the Row. Defaults to the Tooltip's current green value. |
| `b` | `number` | Blue color value of the Row. Defaults to the Tooltip's current blue value. |
| `a` | `number` | Alpha level of the Row. Defaults to 1. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Row` |  |

### SetScript

```lua
function LibQTip-2.0.Row:SetScript(scriptType, handler, arg)
  -> LibQTip-2.0.Row
```

Assigns a script to the Row.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `scriptType` | `LibQTip-2.0.ScriptType` | The column ScriptType. |
| `handler` | `fun(frame: Frame, ...)` | The function called when the script is run. Parameters conform to the given ScriptType. |
| `arg` | `string` | Data to be passed to the script handler. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Row` |  |

### SetTextColor

```lua
function LibQTip-2.0.Row:SetTextColor(r, g, b, a)
  -> LibQTip-2.0.Row
```

Sets the text color for every Cell in the Row.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `r` | `number` | Red color value of the Row's text. Defaults to the red value of the Tooltip's default Font. |
| `g` | `number` | Green color value of the Row's text. Defaults to the green value of the Tooltip's default Font. |
| `b` | `number` | Blue color value of the Row's text. Defaults to the blue value of the Tooltip's default Font. |
| `a` | `number` | Alpha level of the Row's text. Defaults to 1. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Row` |  |

