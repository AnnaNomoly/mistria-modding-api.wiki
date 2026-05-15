# API: MMAPI::Spell::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Activates Spell utility functions and installs the can_cast_spell / cast_spell hook callbacks. Cascades to [[MMAPI::Instance::Enable|API-MMAPI-Instance-Enable]].

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use [[CanCast|API-MMAPI-Spell-CanCast]] and [[Cast|API-MMAPI-Spell-Cast]].

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Spell::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
