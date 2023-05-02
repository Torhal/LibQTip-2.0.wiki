# LibQTip-2.0.Column Methods

## GetCell

```lua
(method) LibQTip-2.0.Column:GetCell(lineIndex: integer, colSpan?: integer, cellProvider?: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

@_param_ `lineIndex` — Line index of the Cell.

@_param_ `colSpan` — The number of columns the Cell will span. Defaults to 1.

@_param_ `cellProvider` — CellProvider to use instead of the default one. Defaults to LibQTip.DefaultCellProvider.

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
    | "OnMouseWheel"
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

# LibQTip-2.0.Column Fields

## Cells

```lua
LibQTip-2.0.Cell[]
```

Cells indexed by Line.

## HorizontalJustification

```lua
JustifyH
```

## Index

```lua
integer
```

The Column's index on its Tooltip

## Tooltip

```lua
LibQTip-2.0.Tooltip
```

## Width

```lua
number
```
