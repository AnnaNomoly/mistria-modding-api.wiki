# API: MMAPI::Fish::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Fish|API-MMAPI-Fish]]

Activates Fish utility hooks. Eagerly installs the fish/dive celebration-data script hooks used by Hooks::AfterFishCelebration and Hooks::AfterDiveCelebration.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Fish::Enable();
```

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency or hook-install status.
