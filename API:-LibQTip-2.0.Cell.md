# Cell

## GetContentHeight

```lua
(method) LibQTip-2.0.Cell:GetContentHeight()
  -> height: number
```

## GetPosition

```lua
(method) LibQTip-2.0.Cell:GetPosition()
  -> lineIndex: number
  2. columnIndex: number
```

Returns the Cell's position within the containing Tooltip.

@_return_ `lineIndex` — The Line index of Cell.

@_return_ `columnIndex` — The Column index of Cell.

## GetSize

```lua
(method) LibQTip-2.0.Cell:GetSize()
  -> width: number
  2. height: number
```

Returns the size of the Cell.

@_return_ `width` — The width of the Cell.

@_return_ `height` — The height of the Cell.

## GetText

```lua
(method) LibQTip-2.0.Cell:GetText()
  -> string
```

Returns the text of the Cell.

## GetTextColor

```lua
(method) LibQTip-2.0.Cell:GetTextColor()
  -> r: number
  2. g: number
  3. b: number
  4. a: number
```

Returns the text color of the Cell.

@_return_ `r` — Red color value of the Cell's text.

@_return_ `g` — Green color value of the Cell's text.

@_return_ `b` — Blue color value of the Cell's text.

@_return_ `a` — Alpha level of the Cell's text.

## OnContentChanged

```lua
(method) LibQTip-2.0.Cell:OnContentChanged()
```

Invoked when the Cell's content changes.

## OnCreation

```lua
(method) LibQTip-2.0.Cell:OnCreation()
```

This method is called on newly created Cells for initialization.

## OnRelease

```lua
(method) LibQTip-2.0.Cell:OnRelease()
```

Invoked when the Cell is released back to its CellProvider.

## SetColSpan

```lua
(method) LibQTip-2.0.Cell:SetColSpan(size: integer)
  -> cell: LibQTip-2.0.Cell
```

Sets the number of Columns the Cell will span. Defaults to 1.

@_param_ `size` — The number of Columns the Cell will span. Providing a negative or zero size will count back from the rightmost Column and update the ColSpan to its effective value.

## SetColor

```lua
(method) LibQTip-2.0.Cell:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

Sets the background color for the Cell.

@_param_ `r` — Red color value of the Cell. Defaults to the Tooltip's current red value.

@_param_ `g` — Green color value of the Cell. Defaults to the Tooltip's current green value.

@_param_ `b` — Blue color value of the Cell. Defaults to the Tooltip's current blue value.

@_param_ `a` — Alpha level of the Cell. Defaults to 1.

## SetFont

```lua
(method) LibQTip-2.0.Cell:SetFont(font?: Font|FontObject)
  -> cell: LibQTip-2.0.Cell
```

@_param_ `font` — The rendering font. Defaults to regular or header font, depending on the cell's designation. [Documentation](https://wowpedia.fandom.com/wiki/UIOBJECT_Font)

## SetJustifyH

```lua
(method) LibQTip-2.0.Cell:SetJustifyH(horizontalJustification: JustifyH)
  -> cell: LibQTip-2.0.Cell
```

@_param_ `horizontalJustification` — Cell-specific justification to use.

```lua
horizontalJustification:
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## SetLeftPadding

```lua
(method) LibQTip-2.0.Cell:SetLeftPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

## SetMaxWidth

```lua
(method) LibQTip-2.0.Cell:SetMaxWidth(maxWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

## SetMinWidth

```lua
(method) LibQTip-2.0.Cell:SetMinWidth(minWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

## SetRightPadding

```lua
(method) LibQTip-2.0.Cell:SetRightPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

## SetScript

```lua
(method) LibQTip-2.0.Cell:SetScript(scriptType: LibQTip-2.0.ScriptType, handler: fun(frame: Frame, ...any), arg?: unknown)
  -> cell: LibQTip-2.0.Cell
```

Assigns a script to the Cell.

@_param_ `scriptType` — The ScriptType to assign to the Cell.

@_param_ `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@_param_ `arg` — Data to be passed to the script function.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## SetText

```lua
(method) LibQTip-2.0.Cell:SetText(text: string)
  -> cell: LibQTip-2.0.Cell
```

@_param_ `text` — The text to display in the Cell.

## SetTextColor

```lua
(method) LibQTip-2.0.Cell:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

Sets the text color for the Cell.

@_param_ `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@_param_ `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@_param_ `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@_param_ `a` — Alpha level of the Cell's text. Defaults to 1.

