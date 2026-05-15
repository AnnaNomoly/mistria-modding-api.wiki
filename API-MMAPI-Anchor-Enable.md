# API: MMAPI::Anchor::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Anchor|API-MMAPI-Anchor]]

Activates Anchor hooks. Installs the Anchor `on_begin_step` script hook so registered callbacks run before the game's per-frame physics tick.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Registering [[Hooks::BeforeBeginStep|API-MMAPI-Anchor-Hooks-BeforeBeginStep]] enables automatically for you.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Anchor::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hook is installed (or already was); otherwise an MMAPI error status.
