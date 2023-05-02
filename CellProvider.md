# LibQTip-2.0.CellProvider Methods

## AcquireCell

```lua
(method) LibQTip-2.0.CellProvider:AcquireCell()
  -> cell: LibQTip-2.0.Cell
```

Acquire a new cell to be displayed in the tooltip. LibQTip manages parent, framelevel, anchors, visibility and size of the cell.

@_return_ `cell` — The acquired cell.

## GetCellPrototype

```lua
(method) LibQTip-2.0.CellProvider:GetCellPrototype()
  -> cellPrototype: LibQTip-2.0.Cell
  2. cellMetatable: LibQTip-2.0.Cell
```

Return the prototype and metatable used to create new cells.

@_return_ `cellPrototype` — The prototype on which cells are based.

@_return_ `cellMetatable` — The metatable used to create a new cell.

## IterateCells

```lua
(method) LibQTip-2.0.CellProvider:IterateCells()
  -> fun(tooltip: table<LibQTip-2.0.Cell, true|nil>, index?: LibQTip-2.0.Cell):LibQTip-2.0.Cell, true|nil
  2. table<LibQTip-2.0.Cell, true|nil>
```

Return an iterator on currently acquired cells.

## ReleaseCell

```lua
(method) LibQTip-2.0.CellProvider:ReleaseCell(cell: LibQTip-2.0.Cell)
```

Release a cell that LibQTip is no longer using. The cell has already been hidden, unanchored and orphaned by LibQTip.

@_param_ `cell` — The cell to release.

# LibQTip-2.0.CellProvider Fields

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

