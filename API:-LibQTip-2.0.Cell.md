# Cell

## CellProvider


```lua
LibQTip-2.0.CellProvider
```

The CellProvider responsible for Cells of this type.

## ColSpan


```lua
integer
```

The number of columns the cell will span. Defaults to 1.

## ColumnIndex


```lua
integer
```

The Column index of Cell.

## FontString


```lua
FontString
```

The FontString used to set and display textual values on the Cell.

## GetColSpan


```lua
(method) LibQTip-2.0.Cell:GetColSpan()
  -> integer
```

 Returns the ColSpan value of the Cell.

## GetColor


```lua
(method) LibQTip-2.0.Cell:GetColor()
  -> red: number
  2. green: number
  3. blue: number
  4. alpha: number
```

 Returns the RGBA numbers for the Cell.

@*return* `red` — Red color, from 0 to 1

@*return* `green` — Green color, from 0 to 1

@*return* `blue` — Blue color, from 0 to 1

@*return* `alpha` — Alpha level, from 0 to 1

## GetContentHeight


```lua
(method) LibQTip-2.0.Cell:GetContentHeight()
  -> height: number
```

 Returns the height of the Cell's FontString.

## GetFont


```lua
(method) LibQTip-2.0.Cell:GetFont()
```

 Returns the Cell's font path, height, and flags.

## GetFontObject


```lua
(method) LibQTip-2.0.Cell:GetFontObject()
```

 Returns the FontObject assigned to the Cell.

## GetJustifyH


```lua
(method) LibQTip-2.0.Cell:GetJustifyH()
  -> JustifyHorizontal
```

## GetLeftPadding


```lua
(method) LibQTip-2.0.Cell:GetLeftPadding()
  -> integer
```

 Returns the left pixel padding of the Cell.

## GetMaxWidth


```lua
(method) LibQTip-2.0.Cell:GetMaxWidth()
  -> integer|nil
```

 Returns the maximum width of the Cell.

## GetMinWidth


```lua
(method) LibQTip-2.0.Cell:GetMinWidth()
  -> integer|nil
```

 Returns the minimum width of the Cell.

## GetPosition


```lua
(method) LibQTip-2.0.Cell:GetPosition()
  -> rowIndex: number
  2. columnIndex: number
```

 Returns the Cell's position within the containing Tooltip.

@*return* `rowIndex` — The Row index of Cell.

@*return* `columnIndex` — The Column index of Cell.

## GetRightPadding


```lua
(method) LibQTip-2.0.Cell:GetRightPadding()
  -> integer
```

 Returns the right pixel padding of the Cell.

## GetSize


```lua
(method) LibQTip-2.0.Cell:GetSize()
  -> width: number
  2. height: number
```

 Returns the size of the Cell.

@*return* `width` — The width of the Cell.

@*return* `height` — The height of the Cell.

## GetText


```lua
(method) LibQTip-2.0.Cell:GetText()
  -> string?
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

@*return* `r` — Red color value of the Cell's text.

@*return* `g` — Green color value of the Cell's text.

@*return* `b` — Blue color value of the Cell's text.

@*return* `a` — Alpha level of the Cell's text.

## HorizontalJustification


```lua
JustifyHorizontal
```

Cell-specific justification to use ("CENTER", "LEFT" or "RIGHT"). Defaults to the justification of the Column where the Cell resides.

## LeftPadding


```lua
integer
```

Pixel padding on the left side of the Cell's value. Defaults to 0.

## MaxWidth


```lua
integer?
```

The maximum width (in pixels) of the Cell. If the Cell's value is textual and exceeds this width, it will wrap to a new line. Must not be less than the value of MinWidth.

## MinWidth


```lua
integer?
```

The minimum width (in pixels) of the Cell. Must not exceed the value of MaxWidth.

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

## RightPadding


```lua
integer
```

Pixel padding on the right side of the Cell's value. Defaults to 0.

## RowIndex


```lua
integer
```

The Row index of Cell.

## SetColSpan


```lua
(method) LibQTip-2.0.Cell:SetColSpan(size: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the number of Columns the Cell will span. Defaults to 1.

@*param* `size` — The number of Columns the Cell will span. Providing a negative or zero size will count back from the rightmost Column and update the ColSpan to its effective value.

## SetColor


```lua
(method) LibQTip-2.0.Cell:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the background color for the Cell.

@*param* `r` — Red color value of the Cell. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the Cell. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the Cell. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the Cell. Defaults to 1.

## SetFont


```lua
(method) LibQTip-2.0.Cell:SetFont(path: string, height: number, flags: string)
  -> cell: LibQTip-2.0.Cell
```

 Sets the Cell's basic font properties.

@*param* `path` — Path to the font file.

@*param* `height` — Size in points.

@*param* `flags` — Any comma-delimited combination of OUTLINE, THICK and MONOCHROME; otherwise must be at least an empty string.

## SetFontObject


```lua
(method) LibQTip-2.0.Cell:SetFontObject(font?: Font|FontObject)
  -> cell: LibQTip-2.0.Cell
```

 Sets the FontObject for the Cell's FontString.

@*param* `font` — The rendering Font. Defaults to the Tooltip's DefaultFont or DefaultHeadingFont, depending on the Cell's designation.

## SetFormattedText


```lua
(method) LibQTip-2.0.Cell:SetFormattedText(format: string, ...unknown)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text displayed in the Cell using format specifiers.
 ***
 Equivalent to:

 ``` lua
 cell:SetText(string.format("format", value))
 ```

 ...but does not create a throwaway Lua string object, resulting in greater memory-usage efficiency.
 ***

@*param* `format` — The format specifiers for the text to display in the Cell.

@*param* `...` — A list of values to be included in the formatted string.

## SetJustifyH


```lua
(method) LibQTip-2.0.Cell:SetJustifyH(horizontalJustification: JustifyHorizontal)
  -> cell: LibQTip-2.0.Cell
```

 Sets the horizontal justification of the Cell's FontString.

@*param* `horizontalJustification` — Cell-specific justification to use.

## SetLeftPadding


```lua
(method) LibQTip-2.0.Cell:SetLeftPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the left pixel padding of the Cell.

## SetMaxWidth


```lua
(method) LibQTip-2.0.Cell:SetMaxWidth(maxWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the maximum width of the Cell.

## SetMinWidth


```lua
(method) LibQTip-2.0.Cell:SetMinWidth(minWidth?: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the minimum width of the Cell.

## SetRightPadding


```lua
(method) LibQTip-2.0.Cell:SetRightPadding(pixels: integer)
  -> cell: LibQTip-2.0.Cell
```

 Sets the right pixel padding of the Cell.

## SetScript


```lua
(method) LibQTip-2.0.Cell:SetScript(scriptType: "OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag", handler: fun(frame: Frame, ...any), arg?: unknown)
  -> cell: LibQTip-2.0.Cell
```

 Assigns a script to the Cell.

@*param* `scriptType` — The ScriptType to assign to the Cell.

@*param* `handler` — The function called when the script is run. Parameters conform to the given ScriptType.

@*param* `arg` — Data to be passed to the script function.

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

 Sets the text displayed in the Cell.

@*param* `text` — The text to display in the Cell.

## SetTextColor


```lua
(method) LibQTip-2.0.Cell:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> cell: LibQTip-2.0.Cell
```

 Sets the text color for the Cell.

@*param* `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@*param* `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@*param* `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@*param* `a` — Alpha level of the Cell's text. Defaults to 1.

## Tooltip


```lua
LibQTip-2.0.Tooltip
```

The Tooltip this Cell belongs to.
