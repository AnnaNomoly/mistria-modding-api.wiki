# API: MMAPI::Pet::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Activates Pet hooks. Installs hooks for heart-point changes, petting, feeding, room start setup, and pet time updates.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Pet::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed or already were; otherwise an MMAPI error status.

## Notes

Registering a `MMAPI::Pet::Hooks::*` callback enables the namespace automatically.
