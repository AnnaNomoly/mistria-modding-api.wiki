# API: MMAPI::Calendar::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Activates Calendar utility functions that directly call game scripts.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use Calendar functions that read game-time scripts: `GetDay`, `TryGetWeekday`, `IsWeekday`, `TryGetSeason`, `IsSeason`, `GetYear`, `GetUnifiedTime`.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Calendar::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
