# API: MMAPI::Crafting::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Activates Crafting utility functions. Eagerly installs the menu initialize/close, pay_component_costs, maximum_crafts, and check_item_craftable script hooks. The initialize hook also latches the active crafting context for `TryGetCurrentContext()`.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Crafting::Enable();
```

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency or hook-install status.
