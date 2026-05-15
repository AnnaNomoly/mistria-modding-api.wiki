# API: MMAPI::ToolbarMenu::Enable

> [[API Reference|API-Reference]] / [[MMAPI::ToolbarMenu|API-MMAPI-ToolbarMenu]]

Activates ToolbarMenu utility functions. Installs the `update@ToolbarMenu@ToolbarMenu` hook so MMAPI can resolve the live ToolbarMenu while the HUD is active, then clears that cached menu when the game returns to the title screen.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use [[ForceUpdate|API-MMAPI-ToolbarMenu-ForceUpdate]].

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::ToolbarMenu::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
