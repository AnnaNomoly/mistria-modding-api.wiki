# API: MMAPI::Display::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Activates Display hooks. Installs the `resize_amount@Display@Display`, `vertigo_draw_with_color`, and `play_heal_vfx` script hooks so registered callbacks fire on display resize, screen-space sprite draws, and heal visual effects respectively.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Registering [[Hooks::AfterDisplayResize|API-MMAPI-Display-Hooks-AfterDisplayResize]], [[Hooks::BeforeVertigoDrawWithColor|API-MMAPI-Display-Hooks-BeforeVertigoDrawWithColor]], or [[Hooks::BeforePlayHealVfx|API-MMAPI-Display-Hooks-BeforePlayHealVfx]] enables automatically for you.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Display::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hook is installed (or already was); otherwise an MMAPI error status.
