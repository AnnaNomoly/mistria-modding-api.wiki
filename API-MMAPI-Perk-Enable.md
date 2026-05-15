# API: MMAPI::Perk::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Perk|API-MMAPI-Perk]]

Enables Perk utility functions.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from `ModuleInitialize`, after `MMAPI::Initialize`, before using [[IsActive|API-MMAPI-Perk-IsActive]].

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Perk::Enable();
```

## Dependencies

`Perk::Enable()` enables [[MMAPI::Instance|API-MMAPI-Instance-Enable]] so it can resolve Ari's context when checking active perks.

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency status.
