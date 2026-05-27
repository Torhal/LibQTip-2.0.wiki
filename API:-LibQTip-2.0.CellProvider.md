## Fields

| Name | Type | Description |
|------|------|-------------|
| CellHeap | `LibQTip-2.0.Cell[]` | Cells available for reuse. |
| CellMetatable | `table<"__index", LibQTip-2.0.Cell>` | The metatable for all Cells from this CellProvider. |
| CellPrototype | `LibQTip-2.0.Cell` | The prototype for all Cells from this CellProvider. |
| Cells | `table<LibQTip-2.0.Cell, true?>` | Cells currently in use. |

## Methods

### AcquireCell

```lua
function LibQTip-2.0.CellProvider:AcquireCell()
  -> LibQTip-2.0.Cell
```

Acquire a new cell to be displayed in the Tooltip.
LibQTip manages parent, frame level, anchors, visibility and size of the Cell.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` |  |

### CellPairs

```lua
function LibQTip-2.0.CellProvider:CellPairs()
  -> fun(tooltip: table<LibQTip-2.0.Cell, true?>, index?: LibQTip-2.0.Cell):LibQTip-2.0.Cell, true?, table<LibQTip-2.0.Cell, true?>
```

Return an iterator on currently acquired Cells.

**Returns:**

| Type | Description |
|------|-------------|
| `fun(tooltip: table<LibQTip-2.0.Cell, true?>, index?: LibQTip-2.0.Cell):LibQTip-2.0.Cell, true?` |  |
| `table<LibQTip-2.0.Cell, true?>` |  |

### GetCellPrototype

```lua
function LibQTip-2.0.CellProvider:GetCellPrototype()
  -> LibQTip-2.0.Cell, table<"__index", LibQTip-2.0.Cell>
```

Return the prototype and metatable used to create new Cells.

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `cellPrototype` | `LibQTip-2.0.Cell` |  |
| `cellMetatable` | `table<"__index", LibQTip-2.0.Cell>` |  |

### ReleaseCell

```lua
function LibQTip-2.0.CellProvider:ReleaseCell(cell)
```

Release a Cell that LibQTip is no longer using. The Cell has already been hidden, unanchored and orphaned by LibQTip.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `cell` | `LibQTip-2.0.Cell` | The Cell to release. |

