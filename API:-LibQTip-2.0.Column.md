Inherits: [LibQTip-2.0.ScriptFrame](LibQTip-2.0.ScriptFrame.md), BackdropTemplate, Frame, Region, ScriptRegion, Object, FrameScriptObject, ScriptRegionResizing, AnimatableObject, ScriptObject, BackdropTemplateMixin

## Fields

| Name | Type | Description |
|------|------|-------------|
| Cells | `LibQTip-2.0.Cell[]` | Cells indexed by Row. |
| HorizontalJustification | `"LEFT" \| "RIGHT" \| "CENTER"` | Default justification to use for Cells in this Column. |
| Index | `number` | The Column's index on its Tooltip |
| Tooltip | `LibQTip-2.0.Tooltip` | The Column's Tooltip. |
| Width | `number` | Width, in pixels. |

## Methods

### GetCell

```lua
function LibQTip-2.0.Column:GetCell(rowIndex, cellProvider)
  -> LibQTip-2.0.Cell
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `rowIndex` | `integer` | Row index of the Cell. |
| `cellProvider` | `LibQTip-2.0.CellProvider` | CellProvider to use instead of the default one. Defaults to LibQTip.DefaultCellProvider. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Cell` |  |

### GetColor

```lua
function LibQTip-2.0.Column:GetColor()
  -> number, number, number, number
```

Returns the RGBA numbers for the Column.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `red` | `number` |  |
| `green` | `number` |  |
| `blue` | `number` |  |
| `alpha` | `number` |  |

### SetColor

```lua
function LibQTip-2.0.Column:SetColor(r, g, b, a)
  -> LibQTip-2.0.Column
```

Sets the background color for the Column.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `r` | `number` | Red color value of the Column. Defaults to the Tooltip's current red value. |
| `g` | `number` | Green color value of the Column. Defaults to the Tooltip's current green value. |
| `b` | `number` | Blue color value of the Column. Defaults to the Tooltip's current blue value. |
| `a` | `number` | Alpha level of the Column. Defaults to 1. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `column` | `LibQTip-2.0.Column` |  |

### SetScript

```lua
function LibQTip-2.0.Column:SetScript(scriptType, handler, arg)
  -> LibQTip-2.0.Column
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `scriptType` | `LibQTip-2.0.ScriptType` | The ScriptType to assign to the Column. |
| `handler` | `fun(frame: Frame, ...)` | The function called when the script is run. Parameters conform to the given ScriptType. |
| `arg` | `unknown` | Data to be passed to the script function. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `column` | `LibQTip-2.0.Column` |  |

### SetTextColor

```lua
function LibQTip-2.0.Column:SetTextColor(r, g, b, a)
  -> LibQTip-2.0.Column
```

Sets the text color for every Cell in the Column.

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
| `column` | `LibQTip-2.0.Column` |  |

