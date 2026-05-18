# API: MMAPI::Input::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Activates Input hooks. Installs the `take_press` and `check_value` script hooks so registered callbacks can observe input-press results and remap inputs before the game evaluates them.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`, if you need the hook-based Input APIs. Registering [[Hooks::AfterTakePress|API-MMAPI-Input-Hooks-AfterTakePress]] or [[Hooks::BeforeCheckValue|API-MMAPI-Input-Hooks-BeforeCheckValue]] enables automatically for you.

The pull-style keybind helpers (`TryParseKeybind`, `IsKeybindPressed`, `IsKeybindDown`, and `Keybind::TryToString`) do not require `Enable()`.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Input::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
