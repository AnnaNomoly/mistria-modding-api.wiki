# API: MMAPI::Weather::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Activates Weather utility functions that directly call game scripts.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use `TryGetWeather`, `IsWeather`, `IsSunny`.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Weather::Enable();
```

> [!TIP]
> Registering [[Weather::Hooks::BeforeGetWeather|API-MMAPI-Weather-Hooks-BeforeGetWeather]] enables automatically Weather for you, so the explicit call is only needed if you want to use utility functions without registering a hook.

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
