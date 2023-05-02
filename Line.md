# LibQTip-2.0.Line Methods

## GetCell

```lua
(method) LibQTip-2.0.Line:GetCell(columnIndex: integer, colSpan?: integer, cellProvider?: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

@_param_ `columnIndex` — Column index of the Cell.

@_param_ `colSpan` — The number of columns the Cell will span. Defaults to 1.

@_param_ `cellProvider` — CellProvider to use instead of the default one. Defaults to LibQTip.DefaultCellProvider.

## Height

```lua
number
```

## ReleaseCell

```lua
(method) LibQTip-2.0.Line:ReleaseCell(columnIndex: integer)
  -> line: LibQTip-2.0.Line
```

@_param_ `columnIndex` — Column index for the Cell.

## SetColor

```lua
(method) LibQTip-2.0.Line:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Line
```

Sets the background color for the Line.

@_param_ `r` — Red color value of the line. Defaults to the Tooltip's current red value.

@_param_ `g` — Green color value of the line. Defaults to the Tooltip's current green value.

@_param_ `b` — Blue color value of the line. Defaults to the Tooltip's current blue value.

@_param_ `a` — Alpha level of the line. Defaults to 1.

## SetScript

```lua
(method) LibQTip-2.0.Line:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: string)
  -> LibQTip-2.0.Line
```

Assigns a script to the Line.

@_param_ `scriptType` — The column ScriptType.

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
(method) LibQTip-2.0.Line:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Line
```

Sets the text color for every Cell in the Line.

@_param_ `r` — Red color value of the Line's text. Defaults to the red value of the tooltip's current font.

@_param_ `g` — Green color value of the Line's text. Defaults to the green value of the tooltip's current font.

@_param_ `b` — Blue color value of the Line's text. Defaults to the blue value of the tooltip's current font.

@_param_ `a` — Alpha level of the Line's text. Defaults to 1.

# LibQTip-2.0.Line Fields

## Cells

```lua
(LibQTip-2.0.Cell|nil)[]
```

Cells indexed by Column.

## Index

```lua
integer
```

The Line's index on its Tooltip

## IsHeader

```lua
true?
```

## Tooltip

```lua
LibQTip-2.0.Tooltip
```

