# API: MMAPI::Inventory::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Inventory|API-MMAPI-Inventory]]

Activates Inventory utility functions that directly call game scripts.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use [[CountItem|API-MMAPI-Inventory-CountItem]] and [[RemoveItem|API-MMAPI-Inventory-RemoveItem]].

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Inventory::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
