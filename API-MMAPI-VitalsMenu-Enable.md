# API: MMAPI::VitalsMenu::Enable

> [[API Reference|API-Reference]] / [[MMAPI::VitalsMenu|API-MMAPI-VitalsMenu]]

Activates VitalsMenu utility functions. Installs the `set_max_health@VitalsMenu@VitalsMenu` hook so MMAPI can resolve the live VitalsMenu while the HUD is active, then clears that cached menu when the game returns to the title screen.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use [[SetMaxHealth|API-MMAPI-VitalsMenu-SetMaxHealth]] and [[SetHealth|API-MMAPI-VitalsMenu-SetHealth]].

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::VitalsMenu::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
