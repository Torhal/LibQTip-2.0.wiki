# Line

## GetCell

```lua
(method) LibQTip-2.0.Row:GetCell(columnIndex: integer, cellProvider?: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

@*param* `columnIndex` — Column index of the Cell.

@*param* `cellProvider` — The CellProvider to use. Defaults to the Cell's Tooltip's default CellProvider.

## Height

```lua
number
```

Height, in pixels.

## Index

```lua
integer
```

The Row's index on its Tooltip

## IsHeading

```lua
true
```

Determines whether the Tooltip's DefaultFont or DefaultHeadingFont should be used for Cells in this Row.

## SetColor

```lua
(method) LibQTip-2.0.Row:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Row
```

 Sets the background color for the Row.

@*param* `r` — Red color value of the Row. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the Row. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the Row. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the Row. Defaults to 1.

## SetScript

```lua
(method) LibQTip-2.0.Row:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: string)
  -> LibQTip-2.0.Row
```

 Assigns a script to the Row.

@*param* `scriptType` — The column ScriptType.

@*param* `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@*param* `arg` — Data to be passed to the script handler.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## SetTextColor

```lua
(method) LibQTip-2.0.Row:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Row
```

 Sets the text color for every Cell in the Row.

@*param* `r` — Red color value of the Row's text. Defaults to the red value of the Tooltip's default Font.

@*param* `g` — Green color value of the Row's text. Defaults to the green value of the Tooltip's default Font.

@*param* `b` — Blue color value of the Row's text. Defaults to the blue value of the Tooltip's default Font.

@*param* `a` — Alpha level of the Row's text. Defaults to 1.
