# API: MMAPI::Player::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Activates Player utility functions that directly call game scripts.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Cascades to [[MMAPI::Bark::Enable|API-MMAPI-Bark-Enable]] and [[MMAPI::Instance::Enable|API-MMAPI-Instance-Enable]].

Required to use most Player functions that read or modify Ari's runtime state through game scripts: `GetHeldItem`, `GetHeldItemId`, `SetHealth`, `ModifyHealth`, `ModifyStamina`, `ModifyMana`, `ModifyEssence`, `ModifyGold`, `ModifyRenown`, `CastSpell`, `EmitBark`, and similar.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Player::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
