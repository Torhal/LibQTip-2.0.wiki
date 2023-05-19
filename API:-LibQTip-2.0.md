# Library

## AcquireTooltip


```lua
(method) LibQTip-2.0:AcquireTooltip(key: string, numColumns?: number, ...JustifyH)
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

```lua
...(param):
    | "LEFT"
    | "RIGHT"
    | "CENTER"
    | "LEFT"
    | "RIGHT"
    | "CENTER"
```

## CellProviderPairs


```lua
(method) LibQTip-2.0:CellProviderPairs()
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. table<string, LibQTip-2.0.CellProvider|nil>
```

 Return an iterator on the registered CellProviders.

## CreateCellProvider


```lua
(method) LibQTip-2.0:CreateCellProvider(templateCellProvider?: LibQTip-2.0.CellProvider)
  -> values: CreateCellProviderValues
```

 Creates a new CellProvider, using an existing CellProvider or the LibQTip-2.0 default CellProvider as a template.

@*param* `templateCellProvider` — An existing CellProvider used as a template for the new CellProvider.

@*return* `values` — The new CellProvider, new Cell prototype, and base Cell prototype.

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

## IsAcquired


```lua
(method) LibQTip-2.0:IsAcquired(key: string)
  -> boolean
```

 Check if a Tooltip has been acquired with the specified key.

@*param* `key` — The Tooltip key.

## RegisterCallback


```lua
fun(target: table, eventName: LibQTip-2.0.EventName, handler: string|fun(eventName: LibQTip-2.0.EventName, ...unknown))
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

## TooltipPairs


```lua
(method) LibQTip-2.0:TooltipPairs()
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. table<string, LibQTip-2.0.Tooltip|nil>
```

 Return an iterator on the acquired Tooltips.

## UnregisterCallback


```lua
fun(target: table, eventName: LibQTip-2.0.EventName)
```

CallbackHandler-1.0 interface.
