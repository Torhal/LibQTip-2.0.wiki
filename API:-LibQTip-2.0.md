## Fields

| Name | Type | Description |
|------|------|-------------|
| CallbackRegistry | `LibQTip-2.0.CallbackRegistry` | CallbackHandler-1.0 interface. |
| CellMetatable | `table<"__index", LibQTip-2.0.Cell>` | The base metatable for all Cells. |
| CellPrototype | `LibQTip-2.0.Cell` | The prototype all Cells are derived from. |
| CellProviderKeys | `string[]` | List of registered CellProviders, sorted alphabetically. |
| CellProviderMetatable | `table<"__index", LibQTip-2.0.CellProvider>` | The base metatable for all CellProviders. |
| CellProviderPrototype | `LibQTip-2.0.CellProvider` | The prototype all CellProviders are derived from. |
| CellProviderRegistry | `table<string, LibQTip-2.0.CellProvider?>` | Registered CellProviders. |
| DefaultCellPrototype | `LibQTip-2.0.Cell` | The library default Cell interface. |
| DefaultCellProvider | `LibQTip-2.0.CellProvider` | The library default CellProvider interface. |
| FrameMetatable | `table<"__index", Frame>` | Used for default Frame methods. |
| ScriptManager | `LibQTip-2.0.ScriptManager` | Manages all library Script interactions. |
| TooltipManager | `LibQTip-2.0.TooltipManager` | Manages all library Tooltip interactions. |

## Methods

### AcquireTooltip

```lua
function LibQTip-2.0:AcquireTooltip(key, numColumns, ...)
  -> LibQTip-2.0.Tooltip
```

Create or retrieve the Tooltip with the given key.
If additional arguments are passed, they are passed to :SetColumnLayout for the acquired Tooltip.
***
Example Tooltip with 5 Columns justified as left, center, left, left, left:
``` lua
local tooltip = LibStub('LibQTip-2.0'):Acquire('MyFooBarTooltip', 5, "LEFT", "CENTER")
```
***

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `key` | `string` | The Tooltip key. A key unique to this Tooltip should be provided to avoid conflicts. |
| `numColumns` | `number` | Minimum number of Columns |
| `...` | `JustifyHorizontal` | Column horizontal justifications ("CENTER", "LEFT" or "RIGHT"). Defaults to "LEFT". |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.Tooltip` |  |

### CellProviderPairs

```lua
function LibQTip-2.0:CellProviderPairs()
  -> ...any
```

Return an iterator on the registered CellProviders.

**Returns:**

| Type | Description |
|------|-------------|
| `...any` |  |

### CreateCellProvider

```lua
function LibQTip-2.0:CreateCellProvider(templateCellProvider)
  -> LibQTip-2.0.CreateCellProviderValues
```

Creates a new CellProvider, using an existing CellProvider or the LibQTip-2.0 default CellProvider as a template.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `templateCellProvider` | `LibQTip-2.0.CellProvider` | An existing CellProvider used as a template for the new CellProvider. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `values` | `LibQTip-2.0.CreateCellProviderValues` |  |

### GetCellProvider

```lua
function LibQTip-2.0:GetCellProvider(key)
  -> LibQTip-2.0.CellProvider?
```

Retrieves a registered CellProvider using the provided key.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `key` | `string` | The CellProvider key. |

**Returns:**

| Type | Description |
|------|-------------|
| `LibQTip-2.0.CellProvider?` |  |

### GetCellProviderKeys

```lua
function LibQTip-2.0:GetCellProviderKeys()
  -> string[]
```

Returns an alphabetically-sorted list of all registered CellProvider keys.

**Returns:**

| Type | Description |
|------|-------------|
| `string[]` |  |

### IsAcquiredTooltip

```lua
function LibQTip-2.0:IsAcquiredTooltip(key)
  -> boolean
```

Check if a Tooltip has been acquired with the specified key.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `key` | `string` | The Tooltip key. |

**Returns:**

| Type | Description |
|------|-------------|
| `boolean` |  |

### RegisterCellProvider

```lua
function LibQTip-2.0:RegisterCellProvider(key, cellProvider)
  -> boolean
```

Registers a CellProvider using the provided key. Registration fails if the key has already been used.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `key` | `string` | The CellProvider key. |
| `cellProvider` | `LibQTip-2.0.CellProvider` | The CellProvider to register. |

**Returns:**

| Name | Type | Description |
|------|------|-------------|
| `isSuccess` | `boolean` |  |

### ReleaseTooltip

```lua
function LibQTip-2.0:ReleaseTooltip(tooltip)
```

Return an acquired Tooltip to the heap. The Tooltip is cleared and hidden.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `tooltip` | `LibQTip-2.0.Tooltip` | The Tooltip to release. Any invalid values are silently ignored. |

### TooltipPairs

```lua
function LibQTip-2.0:TooltipPairs()
  -> ...any
```

Return an iterator on the acquired Tooltips.

**Returns:**

| Type | Description |
|------|-------------|
| `...any` |  |

## Functions

### RegisterCallback

```lua
function LibQTip-2.0.RegisterCallback(target, eventName, handler)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `target` | `table` |  |
| `eventName` | `LibQTip-2.0.EventName` |  |
| `handler` | `string \| fun(eventName: LibQTip-2.0.EventName, ...: unknown, ...)` |  |

### UnregisterCallback

```lua
function LibQTip-2.0.UnregisterCallback(target, eventName)
```

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `target` | `table` |  |
| `eventName` | `LibQTip-2.0.EventName` |  |

