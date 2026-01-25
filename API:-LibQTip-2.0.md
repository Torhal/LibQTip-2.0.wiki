# LibQTip-2.0

## AcquireTooltip


```lua
(method) LibQTip-2.0:AcquireTooltip(key: string, numColumns?: number, ...JustifyHorizontal)
  -> LibQTip-2.0.Tooltip
```

 Create or retrieve the Tooltip with the given key.

 If additional arguments are passed, they are passed to :SetColumnLayout for the acquired Tooltip.

@*param* `key` — The Tooltip key. A key unique to this Tooltip should be provided to avoid conflicts.

@*param* `numColumns` — Minimum number of Columns

@*param* `...` — Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT".

 ***
 Example Tooltip with 5 Columns justified as left, center, left, left, left:
 ``` lua
 local tooltip = LibStub('LibQTip-2.0'):Acquire('MyFooBarTooltip', 5, "LEFT", "CENTER")
 ```
 ***

## CallbackRegistry


```lua
LibQTip-2.0.CallbackRegistry
```

CallbackHandler-1.0 interface.

## CellMetatable


```lua
table<"__index", LibQTip-2.0.Cell>
```

The base metatable for all Cells.

## CellPrototype


```lua
LibQTip-2.0.Cell
```

The prototype all Cells are derived from.

## CellProviderKeys


```lua
string[]
```

List of registered CellProviders, sorted alphabetically.

## CellProviderMetatable


```lua
table<"__index", LibQTip-2.0.CellProvider>
```

The base metatable for all CellProviders.

## CellProviderPairs


```lua
(method) LibQTip-2.0:CellProviderPairs()
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. table<string, LibQTip-2.0.CellProvider|nil>
```

 Return an iterator on the registered CellProviders.

## CellProviderPrototype


```lua
LibQTip-2.0.CellProvider
```

The prototype all CellProviders are derived from.

## CellProviderRegistry


```lua
table<string, LibQTip-2.0.CellProvider|nil>
```

Registered CellProviders.

## CreateCellProvider


```lua
(method) LibQTip-2.0:CreateCellProvider(templateCellProvider?: LibQTip-2.0.CellProvider)
  -> values: LibQTip-2.0.CreateCellProviderValues
```

 Creates a new CellProvider, using an existing CellProvider or the LibQTip-2.0 default CellProvider as a template.

@*param* `templateCellProvider` — An existing CellProvider used as a template for the new CellProvider.

@*return* `values` — The new CellProvider, new Cell prototype, and base Cell prototype.

## DefaultCellPrototype


```lua
LibQTip-2.0.Cell
```

The library default Cell interface.

## DefaultCellProvider


```lua
LibQTip-2.0.CellProvider
```

The library default CellProvider interface.

## FrameMetatable


```lua
table<"__index", Frame>
```

Used for default Frame methods.

## GetCellProvider


```lua
(method) LibQTip-2.0:GetCellProvider(key: string)
  -> LibQTip-2.0.CellProvider|nil
```

 Retrieves a registered CellProvider using the provided key.

@*param* `key` — The CellProvider key.

## GetCellProviderKeys


```lua
(method) LibQTip-2.0:GetCellProviderKeys()
  -> LibQTip-2.0.CellProvider[]
```

 Returns an alphabetically-sorted list of all registered CellProvider keys.

## IsAcquiredTooltip


```lua
(method) LibQTip-2.0:IsAcquiredTooltip(key: string)
  -> boolean
```

 Check if a Tooltip has been acquired with the specified key.

@*param* `key` — The Tooltip key.

## RegisterCallback


```lua
fun(target: table, eventName: "OnRegisterCellProvider"|"OnReleaseTooltip", handler: string|fun(eventName: "OnRegisterCellProvider"|"OnReleaseTooltip", ...unknown))
```

CallbackHandler-1.0 interface.

## RegisterCellProvider


```lua
(method) LibQTip-2.0:RegisterCellProvider(key: string, cellProvider: LibQTip-2.0.CellProvider)
  -> isSuccess: boolean
```

 Registers a CellProvider using the provided key. Registration fails if the key has already been used.

@*param* `key` — The CellProvider key.

@*param* `cellProvider` — The CellProvider to register.

@*return* `isSuccess` — Whether or not the CellProvider was successfully registered.

## ReleaseTooltip


```lua
(method) LibQTip-2.0:ReleaseTooltip(tooltip: LibQTip-2.0.Tooltip)
```

 Return an acquired Tooltip to the heap. The Tooltip is cleared and hidden.

@*param* `tooltip` — The Tooltip to release. Any invalid values are silently ignored.

## ScriptManager


```lua
LibQTip-2.0.ScriptManager
```

Manages all library Script interactions.

## TooltipManager


```lua
LibQTip-2.0.TooltipManager
```

Manages all library Tooltip interactions.

## TooltipPairs


```lua
(method) LibQTip-2.0:TooltipPairs()
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. table<string, LibQTip-2.0.Tooltip|nil>
```

 Return an iterator on the acquired Tooltips.

## UnregisterCallback


```lua
fun(target: table, eventName: "OnRegisterCellProvider"|"OnReleaseTooltip")
```

CallbackHandler-1.0 interface.

## Version


```lua
table
```
