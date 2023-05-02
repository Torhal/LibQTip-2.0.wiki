# LibQTip-2.0 Methods

## Acquire

```lua
(method) LibQTip-2.0:Acquire(key: string, numColumns?: number, ...JustifyH)
  -> LibQTip-2.0.Tooltip
```

Create or retrieve the tooltip with the given key.

If additional arguments are passed, they are passed to :SetColumnLayout for the acquired tooltip.

@_param_ `key` — The tooltip key. Any value that can be used as a table key is accepted though you should try to provide unique keys to avoid conflicts.<br>Numbers and booleans should be avoided and strings should be carefully chosen to avoid namespace clashes - no "MyTooltip" - you have been warned!

@_param_ `numColumns` — Minimum number of columns

@_param_ `...` — Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

```lua
...(param):
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

Example tooltip with 5 columns justified as left, center, left, left, left:

``` lua
local tooltip = LibStub('LibQTip-2.0'):Acquire('MyFooBarTooltip', 5, "LEFT", "CENTER")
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

@_param_ `templateCellProvider` — An existing provider used as a template for the new provider.

@_return_ `newCellProvider` — The new CellProvider.

@_return_ `newCellPrototype` — The prototype of the new cell. It must be extended with the mandatory :Initialize() and :Setup() methods.

@_return_ `baseCellPrototype` — The prototype of baseProvider cells. It may be used to call base cell methods.

## IsAcquired

```lua
(method) LibQTip-2.0:IsAcquired(key: string)
  -> boolean
```

Check if a given tooltip has been acquired.

@_param_ `key` — - The tooltip key.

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

@_param_ `tooltip` — The tooltip to release. Any invalid values are silently ignored.

# LibQTip-2.0 Internals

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

