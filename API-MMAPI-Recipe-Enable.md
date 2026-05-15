# API: MMAPI::Recipe::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Recipe|API-MMAPI-Recipe]]

Enables Recipe utility functions and installs the Recipe hook group.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from `ModuleInitialize`, after `MMAPI::Initialize`, before using Recipe helpers such as [[Unlock|API-MMAPI-Recipe-Unlock]], [[SetComponentCount|API-MMAPI-Recipe-SetComponentCount]], or [[SetComponentDuration|API-MMAPI-Recipe-SetComponentDuration]].

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Recipe::Enable();
```

Registering [[Hooks::AfterGenerateInfusions|API-MMAPI-Recipe-Hooks-AfterGenerateInfusions]] also enables Recipe automatically.

## Dependencies

`Recipe::Enable()` enables:

| Namespace | Why |
| --------- | --- |
| [[MMAPI::Instance|API-MMAPI-Instance-Enable]] | Required for Ari context. |
| [[MMAPI::Item|API-MMAPI-Item-Enable]] | Required for item component helpers. |

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency or hook-install status.
