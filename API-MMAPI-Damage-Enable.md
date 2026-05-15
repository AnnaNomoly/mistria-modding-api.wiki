# API: MMAPI::Damage::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Damage|API-MMAPI-Damage]]

Activates Damage utility functions. Eagerly installs the damage script hook shared by Hooks::BeforeDamage and Hooks::AfterDamage.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Damage::Enable();
```

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency or hook-install status.
