# API: MMAPI::StatusEffect::Enable

Activates StatusEffect utility functions that directly call game scripts.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Cascades to [`MMAPI::Calendar::Enable`](API-MMAPI-Calendar-Enable.md) (`RegisterForDuration` uses unified time).

Required to use:

- [`RegisterPersistent`](API-MMAPI-StatusEffect-RegisterPersistent.md) / [`RegisterForDuration`](API-MMAPI-StatusEffect-RegisterForDuration.md)
- [`Cancel`](API-MMAPI-StatusEffect-Cancel.md), `CancelAll`

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::StatusEffect::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
