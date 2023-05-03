# LibQTip-2.0

## Acquire


```lua
(method) LibQTip-2.0:Acquire(key: string, numColumns?: number, ...JustifyH)
  -> LibQTip-2.0.Tooltip
```

 Create or retrieve the tooltip with the given key.

 If additional arguments are passed, they are passed to :SetColumnLayout for the acquired tooltip.

@*param* `key` — The tooltip key. Any value that can be used as a table key is accepted though you should try to provide unique keys to avoid conflicts.<br>Numbers and booleans should be avoided and strings should be carefully chosen to avoid namespace clashes - no "MyTooltip" - you have been warned!

@*param* `numColumns` — Minimum number of columns

@*param* `...` — Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

 Example tooltip with 5 columns justified as left, center, left, left, left:

 local tooltip = LibStub('LibQTip-2.0'):Acquire('MyFooBarTooltip', 5, "LEFT", "CENTER")

## CellMetatable


```lua
table<"__index", LibQTip-2.0.Cell>
```

## CellPrototype


```lua
LibQTip-2.0.Cell
```

## CellProviderMetatable


```lua
table<"__index", LibQTip-2.0.CellProvider>
```

## CellProviderPrototype


```lua
LibQTip-2.0.CellProvider
```

## CreateCellProvider


```lua
(method) LibQTip-2.0:CreateCellProvider(templateCellProvider?: LibQTip-2.0.CellProvider)
  -> newCellProvider: LibQTip-2.0.CellProvider
  2. newCellPrototype: LibQTip-2.0.Cell
  3. baseCellPrototype: LibQTip-2.0.Cell
```

 Convenience method to create a new cell provider.

 Although one can use anything that matches the CellProvider and Cell interfaces, this method provides an easy way to create new providers.

@*param* `templateCellProvider` — An existing provider used as a template for the new provider.

@*return* `newCellProvider` — The new CellProvider.

@*return* `newCellPrototype` — The prototype of the new cell. It must be extended with the mandatory :Initialize() and :Setup() methods.

@*return* `baseCellPrototype` — The prototype of baseProvider cells. It may be used to call base cell methods.

## DefaultCellPrototype


```lua
LibQTip-2.0.Cell
```

## DefaultCellProvider


```lua
LibQTip-2.0.CellProvider
```

## FrameMetatable


```lua
table<"__index", Frame>
```

## IsAcquired


```lua
(method) LibQTip-2.0:IsAcquired(key: string)
  -> boolean
```

 Check if a given tooltip has been acquired.

@*param* `key` — - The tooltip key.

## IterateTooltips


```lua
(method) LibQTip-2.0:IterateTooltips()
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. table<string, LibQTip-2.0.Tooltip|nil>
```

 Return an iterator on the acquired tooltips.

## Release


```lua
(method) LibQTip-2.0:Release(tooltip: LibQTip-2.0.Tooltip)
```

 Return an acquired tooltip to the heap. The tooltip is cleared and hidden.

@*param* `tooltip` — The tooltip to release. Any invalid values are silently ignored.

## ScriptManager


```lua
LibQTip-2.0.ScriptManager
```

## TooltipManager


```lua
LibQTip-2.0.TooltipManager
```

## Version


```lua
table
```


---

# LibQTip-2.0.Cell

## CellProvider


```lua
LibQTip-2.0.CellProvider
```

## ColSpan


```lua
integer
```

The number of columns the cell will span. Defaults to 1.

## ColumnIndex


```lua
integer
```

## FontString


```lua
FontString
```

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

 Returns the cell's position within the containing tooltip.

@*return* `lineIndex` — The line index of cell.

@*return* `columnIndex` — The column index of cell.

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

@*return* `r` — Red color value of the Cell's text.

@*return* `g` — Green color value of the Cell's text.

@*return* `b` — Blue color value of the Cell's text.

@*return* `a` — Alpha level of the Cell's text.

## HorizontalJustification


```lua
JustifyH
```

Cell-specific justification to use ("CENTER", "LEFT" or "RIGHT"). Defaults to the justification of the Column where the Cell resides.

## LeftPadding


```lua
integer
```

Pixel padding on the left side of the Cell's value. Defaults to 0.

## LineIndex


```lua
integer
```

## MaxWidth


```lua
integer
```

The maximum width (in pixels) of the Cell. If the Cell's value is textual and exceeds this width, it will wrap to a new line. Must not be less than the value of MinWidth.

## MinWidth


```lua
integer
```

The minimum width (in pixels) of the Cell. Must not exceed the value of MaxWidth.

## OnCreation


```lua
(method) LibQTip-2.0.Cell:OnCreation()
```

 This method is called on newly created Cells for initialization.

## OnRelease


```lua
(method) LibQTip-2.0.Cell:OnRelease()
```

## RightPadding


```lua
integer
```

Pixel padding on the right side of the Cell's value. Defaults to 0.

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
(method) LibQTip-2.0.Cell:SetFont(font?: Font|FontObject)
  -> cell: LibQTip-2.0.Cell
```

@*param* `font` — The rendering font. Defaults to regular or header font, depending on the cell's designation.

## SetJustifyH


```lua
(method) LibQTip-2.0.Cell:SetJustifyH(horizontalJustification: JustifyH)
  -> cell: LibQTip-2.0.Cell
```

@*param* `horizontalJustification` — Cell-specific justification to use.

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
(method) LibQTip-2.0.Cell:SetScript(scriptType: "OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag", handler: fun(frame: Frame, ...any), arg?: unknown)
  -> cell: LibQTip-2.0.Cell
```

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


---

# LibQTip-2.0.CellProvider

## AcquireCell


```lua
(method) LibQTip-2.0.CellProvider:AcquireCell()
  -> cell: LibQTip-2.0.Cell
```

 Acquire a new cell to be displayed in the tooltip. LibQTip manages parent, framelevel, anchors, visibility and size of the cell.

@*return* `cell` — The acquired cell.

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

## GetCellPrototype


```lua
(method) LibQTip-2.0.CellProvider:GetCellPrototype()
  -> cellPrototype: LibQTip-2.0.Cell
  2. cellMetatable: LibQTip-2.0.Cell
```

 Return the prototype and metatable used to create new cells.

@*return* `cellPrototype` — The prototype on which cells are based.

@*return* `cellMetatable` — The metatable used to create a new cell.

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

@*param* `cell` — The cell to release.


---

# LibQTip-2.0.Column

## Cells


```lua
LibQTip-2.0.Cell[]
```

Cells indexed by Line.

## GetCell


```lua
(method) LibQTip-2.0.Column:GetCell(lineIndex: integer, colSpan?: integer, cellProvider?: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

@*param* `lineIndex` — Line index of the Cell.

@*param* `colSpan` — The number of columns the Cell will span. Defaults to 1.

@*param* `cellProvider` — CellProvider to use instead of the default one. Defaults to LibQTip.DefaultCellProvider.

## HorizontalJustification


```lua
JustifyH
```

## Index


```lua
integer
```

The Column's index on its Tooltip

## SetColor


```lua
(method) LibQTip-2.0.Column:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> column: LibQTip-2.0.Column
```

 Sets the background color for the Column.

@*param* `r` — Red color value of the Column. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the Column. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the Column. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the Column. Defaults to 1.

## SetScript


```lua
(method) LibQTip-2.0.Column:SetScript(scriptType: "OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag", handler: fun(frame: Frame, ...any), arg?: unknown)
  -> column: LibQTip-2.0.Column
```

@*param* `scriptType` — The ScriptType to assign to the Column.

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

## SetTextColor


```lua
(method) LibQTip-2.0.Column:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> column: LibQTip-2.0.Column
```

 Sets the text color for every Cell in the Column.

@*param* `r` — Red color value of the Cell's text. Defaults to the red value of the Cell's FontString.

@*param* `g` — Green color value of the Cell's text. Defaults to the green value of the Cell's FontString.

@*param* `b` — Blue color value of the Cell's text. Defaults to the blue value of the Cell's FontString.

@*param* `a` — Alpha level of the Cell's text. Defaults to 1.

## Tooltip


```lua
LibQTip-2.0.Tooltip
```

## Width


```lua
number
```


---

# LibQTip-2.0.Line

## Cells


```lua
(LibQTip-2.0.Cell|nil)[]
```

Cells indexed by Column.

## GetCell


```lua
(method) LibQTip-2.0.Line:GetCell(columnIndex: integer, colSpan?: integer, cellProvider?: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

@*param* `columnIndex` — Column index of the Cell.

@*param* `colSpan` — The number of columns the Cell will span. Defaults to 1.

@*param* `cellProvider` — CellProvider to use instead of the default one. Defaults to the Cell's Tooltip's default CellProvider.

## Height


```lua
number
```

## Index


```lua
integer
```

The Line's index on its Tooltip

## IsHeader


```lua
true?
```

## ReleaseCell


```lua
(method) LibQTip-2.0.Line:ReleaseCell(columnIndex: integer)
  -> line: LibQTip-2.0.Line
```

@*param* `columnIndex` — Column index for the Cell.

## SetColor


```lua
(method) LibQTip-2.0.Line:SetColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Line
```

 Sets the background color for the Line.

@*param* `r` — Red color value of the line. Defaults to the Tooltip's current red value.

@*param* `g` — Green color value of the line. Defaults to the Tooltip's current green value.

@*param* `b` — Blue color value of the line. Defaults to the Tooltip's current blue value.

@*param* `a` — Alpha level of the line. Defaults to 1.

## SetScript


```lua
(method) LibQTip-2.0.Line:SetScript(scriptType: "OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag", handler: fun(frame: Frame, ...any), arg?: string)
  -> LibQTip-2.0.Line
```

 Assigns a script to the Line.

@*param* `scriptType` — The column ScriptType.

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

## SetTextColor


```lua
(method) LibQTip-2.0.Line:SetTextColor(r?: number, g?: number, b?: number, a?: number)
  -> LibQTip-2.0.Line
```

 Sets the text color for every Cell in the Line.

@*param* `r` — Red color value of the Line's text. Defaults to the red value of the tooltip's current font.

@*param* `g` — Green color value of the Line's text. Defaults to the green value of the tooltip's current font.

@*param* `b` — Blue color value of the Line's text. Defaults to the blue value of the tooltip's current font.

@*param* `a` — Alpha level of the Line's text. Defaults to 1.

## Tooltip


```lua
LibQTip-2.0.Tooltip
```


---

# LibQTip-2.0.ReleaseHandler


```lua
fun(frame: Frame, delay: number)
```


---

# LibQTip-2.0.ScriptFrame


---

# LibQTip-2.0.ScriptManager

## CallScriptHandler


```lua
(method) LibQTip-2.0.ScriptManager:CallScriptHandler(frame: LibQTip-2.0.ScriptFrame, scriptType: "OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag", ...any)
```

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```

## ClearScripts


```lua
(method) LibQTip-2.0.ScriptManager:ClearScripts(frame: LibQTip-2.0.ScriptFrame)
```

 Clears all scripts matching a LibQTip-2.0.ScriptType from the frame.

## DefaultHighlightTexturePath


```lua
string
```

## FrameScriptMetadata


```lua
table<LibQTip-2.0.ScriptFrame, table<"OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag", (LibQTip-2.0.ScriptMetadata)?>?>
```

## HighlightTexture


```lua
unknown
```

## RawSetScript


```lua
(method) LibQTip-2.0.ScriptManager:RawSetScript(frame: LibQTip-2.0.ScriptFrame, scriptType: ScriptFrame, handler?: function)
```

## SetScript


```lua
(method) LibQTip-2.0.ScriptManager:SetScript(frame: LibQTip-2.0.ScriptFrame, scriptType: "OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag", handler?: fun(arg: any, ...any), ...unknown)
```

@*param* `...` — Data to be passed to the script function.

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```


---

# LibQTip-2.0.ScriptMetadata

## Handler


```lua
fun(frame: LibQTip-2.0.ScriptFrame, ...any)
```

## Parameters


```lua
table?
```


---

# LibQTip-2.0.ScriptType

```lua
LibQTip-2.0.ScriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
```


```lua
"OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag"
```


---

# LibQTip-2.0.ScriptTypeMetadata


```lua
table<"OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag", (LibQTip-2.0.ScriptMetadata)?>
```


---

# LibQTip-2.0.Slider

## ScrollFrame


```lua
ScrollFrame
```


---

# LibQTip-2.0.Timer

## AlternateFrame


```lua
Frame?
```

## CheckElapsed


```lua
number
```

## Delay


```lua
number
```

## Elapsed


```lua
number
```

## Tooltip


```lua
LibQTip-2.0.Tooltip
```


---

# LibQTip-2.0.Tooltip

## AddColumn


```lua
(method) LibQTip-2.0.Tooltip:AddColumn(horizontalJustification?: JustifyH)
  -> LibQTip-2.0.Column
```

 Add a new column to the right of the tooltip.

@*param* `horizontalJustification` — The horizontal justification of cells in this column ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

## AddHeader


```lua
(method) LibQTip-2.0.Tooltip:AddHeader(...string)
  -> line: LibQTip-2.0.Line
```

 Add a new header line at the bottom of the tooltip.

 Provided values are displayed on the line with the header font. Nil values are ignored. If the number of values is greater than the number of columns, an error is raised.

@*param* `...` — Value to be displayed in each column of the line.

## AddLine


```lua
(method) LibQTip-2.0.Tooltip:AddLine(...string)
  -> line: LibQTip-2.0.Line
```

 Add a new line at the bottom of the tooltip.
 Provided values are displayed on the line with the regular font. Nil values are ignored. If the number of values is greater than the number of columns, an error is raised.

@*param* `...` — Value to be displayed in each column of the line.

## AddSeparator


```lua
(method) LibQTip-2.0.Tooltip:AddSeparator(height?: number, r?: number, g?: number, b?: number, a?: number)
  -> line: LibQTip-2.0.Line
```

 Adds a graphical separator line at the bottom of the tooltip.

@*param* `height` — Height, in pixels, of the separator. Defaults to 1.

@*param* `r` — Red color value of the separator. Defaults to NORMAL_FONT_COLOR.r

@*param* `g` — Green color value of the separator. Defaults to NORMAL_FONT_COLOR.g

@*param* `b` — Blue color value of the separator. Defaults to NORMAL_FONT_COLOR.b

@*param* `a` — Alpha level of the separator. Defaults to 1.

## AutoHideTimerFrame


```lua
(LibQTip-2.0.Timer)?
```

## CellProvider


```lua
LibQTip-2.0.CellProvider
```

## Clear


```lua
(method) LibQTip-2.0.Tooltip:Clear()
  -> LibQTip-2.0.Tooltip
```

 Reset the contents of the tootip. The column layout is preserved but all lines are wiped.

## ColSpanWidths


```lua
table<string, number|nil>
```

## Columns


```lua
(LibQTip-2.0.Column|nil)[]
```

## GetColumn


```lua
(method) LibQTip-2.0.Tooltip:GetColumn(columnIndex: integer)
  -> LibQTip-2.0.Column
```

## GetColumnCount


```lua
(method) LibQTip-2.0.Tooltip:GetColumnCount()
  -> columnCount: number
```

 Returns the total number of columns of the tooltip.

@*return* `columnCount` — The number of columns added using :SetColumnLayout or :AddColumn.

## GetDefaultCellProvider


```lua
(method) LibQTip-2.0.Tooltip:GetDefaultCellProvider()
  -> LibQTip-2.0.CellProvider
```

 Return the CellProvider used for cell functionality.

## GetDefaultFont


```lua
(method) LibQTip-2.0.Tooltip:GetDefaultFont()
  -> Font
```

 Return the font used for regular lines.

## GetDefaultHeaderFont


```lua
(method) LibQTip-2.0.Tooltip:GetDefaultHeaderFont()
  -> Font
```

 Return the font used for header lines.

## GetLine


```lua
(method) LibQTip-2.0.Tooltip:GetLine(lineIndex: integer)
  -> LibQTip-2.0.Line
```

## GetLineCount


```lua
(method) LibQTip-2.0.Tooltip:GetLineCount()
  -> lineCount: number
```

 Returns the total number of lines of the tooltip.

@*return* `lineCount` — The number of lines added using :AddLine or :AddHeader.

## HeaderFont


```lua
Font
```

## Height


```lua
number
```

## HookScript


```lua
(method) LibQTip-2.0.Tooltip:HookScript()
```

 Disallow the use of the HookScript method to avoid one AddOn breaking all others.

## HorizontalCellMargin


```lua
number
```

## IsAcquiredBy


```lua
(method) LibQTip-2.0.Tooltip:IsAcquiredBy(key: string)
  -> boolean
```

 Determine whether or not the tooltip has been acquired by the specified key.

@*param* `key` — The key to check.

## Key


```lua
string
```

## Lines


```lua
(LibQTip-2.0.Line|nil)[]
```

## RegularFont


```lua
Font
```

## Release


```lua
(method) LibQTip-2.0.Tooltip:Release()
```

 Release the tooltip

## Scripts


```lua
table<"OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnReceiveDrag", true|nil>?
```

## ScrollChild


```lua
Frame
```

## ScrollFrame


```lua
ScrollFrame
```

## ScrollStep


```lua
number
```

## SetAutoHideDelay


```lua
(method) LibQTip-2.0.Tooltip:SetAutoHideDelay(delay?: number, alternateFrame?: Frame, releaseHandler?: fun(frame: Frame, delay: number))
  -> LibQTip-2.0.Tooltip
```

 Sets the length of time in which the mouse pointer can be outside of the tooltip, or an alternate frame, before the tooltip is automatically hidden and then released.

@*param* `delay` — Whole or fractional seconds.

@*param* `alternateFrame` — If specified, the tooltip will not be automatically hidden while the mouse pointer is over it.

@*param* `releaseHandler` — Called when the tooltip is released. Generally used to clean up a reference an AddOn has to the tooltip frame, since another AddOn can subsequently acquire it.

 Usage:

 :SetAutoHideDelay(0.25) => hides after 0.25sec outside of the tooltip

 :SetAutoHideDelay(0.25, someFrame) => hides after 0.25sec outside of both the tooltip and someFrame

 :SetAutoHideDelay() => disable auto-hiding (default)

## SetCellMarginH


```lua
(method) LibQTip-2.0.Tooltip:SetCellMarginH(size: integer)
  -> LibQTip-2.0.Tooltip
```

 Sets the horizontal margin size of all cells within the tooltip. This function can only be used before the tooltip has had lines set.

@*param* `size` — The desired margin size. Must be a positive number or zero.

## SetCellMarginV


```lua
(method) LibQTip-2.0.Tooltip:SetCellMarginV(size: integer)
  -> LibQTip-2.0.Tooltip
```

 Sets the vertical margin size of all cells within the tooltip. This function can only be used before the tooltip has had lines set.

@*param* `size` — The desired margin size. Must be a positive number or zero.

## SetColumnLayout


```lua
(method) LibQTip-2.0.Tooltip:SetColumnLayout(columnCount: number, ...JustifyH)
  -> LibQTip-2.0.Tooltip
```

 Ensure the tooltip has at least the passed number of columns, adding new columns if need be.

 The justification of existing columns is reset to the passed values.

@*param* `columnCount` — Minimum number of columns

@*param* `...` — Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

 Example tooltip with 5 columns justified as left, center, left, left, left:

 tooltip:SetColumnLayout(5, "LEFT", "CENTER")

## SetDefaultCellProvider


```lua
(method) LibQTip-2.0.Tooltip:SetDefaultCellProvider(cellProvider: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Tooltip
```

 Define the CellProvider to be used for all cell functionality.

@*param* `cellProvider` — The new default CellProvider.

## SetDefaultFont


```lua
(method) LibQTip-2.0.Tooltip:SetDefaultFont(font: Font|FontObject)
  -> LibQTip-2.0.Tooltip
```

 Define the font used when adding new lines.

@*param* `font` — The new default font.

## SetDefaultHeaderFont


```lua
(method) LibQTip-2.0.Tooltip:SetDefaultHeaderFont(font: Font|FontObject)
  -> LibQTip-2.0.Tooltip
```

 Define the font used when adding new header lines.

@*param* `font` — The new default font.

## SetHighlightTexCoord


```lua
(method) LibQTip-2.0.Tooltip:SetHighlightTexCoord(...number)
  -> LibQTip-2.0.Tooltip
```

 Works identically to the default UI's texture:SetTexCoord() API, for the tooltip's highlight texture.

@*param* `...` — Arguments to pass to texture:SetTexCoord()

## SetHighlightTexture


```lua
(method) LibQTip-2.0.Tooltip:SetHighlightTexture(...string)
  -> LibQTip-2.0.Tooltip
```

 Sets the texture of the highlight when mousing over a line or cell that has a script assigned to it.

 Works identically to the default UI's texture:SetTexture() API.

@*param* `...` — Arguments to pass to texture:SetTexture()

## SetScript


```lua
(method) LibQTip-2.0.Tooltip:SetScript(scriptType: "OnEnter"|"OnLeave"|"OnMouseDown"|"OnMouseUp"|"OnMouseWheel"...(+1), handler?: fun(arg: any, ...any))
  -> LibQTip-2.0.Tooltip
```

```lua
scriptType:
    | "OnEnter"
    | "OnLeave"
    | "OnMouseDown"
    | "OnMouseUp"
    | "OnReceiveDrag"
    | "OnMouseWheel"
```

## SetScrollStep


```lua
(method) LibQTip-2.0.Tooltip:SetScrollStep(step: number)
  -> LibQTip-2.0.Tooltip
```

 Set the step size for the scroll bar

@*param* `step` — The new step size.

## Slider


```lua
LibQTip-2.0.Slider
```

## SmartAnchorTo


```lua
(method) LibQTip-2.0.Tooltip:SmartAnchorTo(frame: Frame)
  -> LibQTip-2.0.Tooltip
```

 Smartly anchor the tooltip to the given frame and ensure that it is always on screen.

@*param* `frame` — The frame that will serve as the tooltip anchor.

## UpdateScrolling


```lua
(method) LibQTip-2.0.Tooltip:UpdateScrolling(maxHeight?: number)
  -> LibQTip-2.0.Tooltip
```

 Resizes the tooltip to fit the screen and show a scrollbar if needed.

@*param* `maxHeight` — Maximum tooltip height in pixels.

## VerticalCellMargin


```lua
number
```

## Width


```lua
number
```


---

# LibQTip-2.0.TooltipManager

## AcquireCell


```lua
(method) LibQTip-2.0.TooltipManager:AcquireCell(tooltip: LibQTip-2.0.Tooltip, line: LibQTip-2.0.Line, column: LibQTip-2.0.Column, rightColumnIndex: integer, cellProvider: LibQTip-2.0.CellProvider)
  -> LibQTip-2.0.Cell
```

 Returns a cell for the given tooltip from the given provider

@*param* `line` — Line index for the Cell.

@*param* `column` — Column index for the Cell.

## AcquireColumn


```lua
(method) LibQTip-2.0.TooltipManager:AcquireColumn(tooltip: LibQTip-2.0.Tooltip, columnIndex: integer, horizontalJustification: JustifyH)
  -> LibQTip-2.0.Column
```

@*param* `tooltip` — The tooltip for which the Column is being acquired

@*param* `columnIndex` — Column number to set.

@*param* `horizontalJustification` — The horizontal justification of cells in this column ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

## AcquireLine


```lua
(method) LibQTip-2.0.TooltipManager:AcquireLine(tooltip: LibQTip-2.0.Tooltip, lineIndex: integer)
  -> LibQTip-2.0.Line
```

## AcquireTimer


```lua
(method) LibQTip-2.0.TooltipManager:AcquireTimer(tooltip: LibQTip-2.0.Tooltip)
  -> LibQTip-2.0.Timer
```

## AcquireTooltip


```lua
(method) LibQTip-2.0.TooltipManager:AcquireTooltip(key: string)
  -> LibQTip-2.0.Tooltip
```

 Returns a tooltip

## ActiveReleases


```lua
table<LibQTip-2.0.Tooltip, true|nil>
```

## ActiveTooltips


```lua
table<string, LibQTip-2.0.Tooltip|nil>
```

## AdjustCellSizes


```lua
(method) LibQTip-2.0.TooltipManager:AdjustCellSizes(tooltip: LibQTip-2.0.Tooltip)
```

## AdjustColumnWidth


```lua
(method) LibQTip-2.0.TooltipManager:AdjustColumnWidth(tooltip: LibQTip-2.0.Tooltip, column: LibQTip-2.0.Column, width: number)
```

## AdjustTooltipSize


```lua
(method) LibQTip-2.0.TooltipManager:AdjustTooltipSize(tooltip: LibQTip-2.0.Tooltip)
```

 Add 2 pixels to height so dangling letters (g, y, p, j, etc) are not clipped.

## CleanupLayouts


```lua
(method) LibQTip-2.0.TooltipManager:CleanupLayouts()
```

## ColumnHeap


```lua
LibQTip-2.0.Column[]
```

## ColumnMetatable


```lua
table<"__index", LibQTip-2.0.Column>
```

## ColumnPrototype


```lua
LibQTip-2.0.Column
```

## DefaultBackdrop


```lua
backdropInfo
```

## LayoutRegistry


```lua
table<LibQTip-2.0.Tooltip, true|nil>
```

## LineHeap


```lua
LibQTip-2.0.Line[]
```

## LineMetatable


```lua
table<"__index", LibQTip-2.0.Line>
```

## LinePrototype


```lua
LibQTip-2.0.Line
```

## OnReleaseHandlers


```lua
table<LibQTip-2.0.Tooltip, fun(frame: Frame, delay: number)>
```

## PixelSize


```lua
TooltipPixelSize
```

## RegisterForCleanup


```lua
(method) LibQTip-2.0.TooltipManager:RegisterForCleanup(tooltip: LibQTip-2.0.Tooltip)
```

## ReleaseCell


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseCell(cell: LibQTip-2.0.Cell)
```

 Cleans the cell hands it to its provider for storing

## ReleaseColumn


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseColumn(column: LibQTip-2.0.Column)
```

## ReleaseLine


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseLine(line: LibQTip-2.0.Line)
```

## ReleaseTimer


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseTimer(timerFrame: LibQTip-2.0.Timer)
```

## ReleaseTooltip


```lua
(method) LibQTip-2.0.TooltipManager:ReleaseTooltip(tooltip: LibQTip-2.0.Tooltip)
```

 Cleans the tooltip and stores it in the cache

## SetTooltipSize


```lua
(method) LibQTip-2.0.TooltipManager:SetTooltipSize(tooltip: LibQTip-2.0.Tooltip, width: number, height: number)
```

## TableHeap


```lua
table[]
```

## TimerHeap


```lua
LibQTip-2.0.Timer[]
```

## TooltipHeap


```lua
LibQTip-2.0.Tooltip[]
```

## TooltipMetatable


```lua
table<"__index", LibQTip-2.0.Tooltip>
```

## TooltipPrototype


```lua
LibQTip-2.0.Tooltip
```


---

# TooltipPixelSize

## CellPadding


```lua
10
```

## HorizontalCellMargin


```lua
6
```

## VerticalCellMargin


```lua
3
```
