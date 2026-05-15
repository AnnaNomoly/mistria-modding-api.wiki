# API: MMAPI::Cutscene::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Cutscene|API-MMAPI-Cutscene]]

Activates Cutscene utility functions. Installs the `is_running@Mist@Mist` hook so the cached cutscene-running flag is kept up to date (cleared on return-to-title via the setup_main_screen pub/sub).

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Cutscene::Enable();
```

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency or hook-install status.
