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
