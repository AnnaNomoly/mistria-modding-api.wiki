# API: MMAPI::Equipment::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Equipment|API-MMAPI-Equipment]]

Activates Equipment hooks. Installs the `get_equipment_bonus_from@Ari@Ari` script hook so registered callbacks can observe and override Ari's per-infusion equipment bonus computations.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Registering [[Hooks::AfterGetEquipmentBonus|API-MMAPI-Equipment-Hooks-AfterGetEquipmentBonus]] enables automatically for you.

The pull-style helpers (`GetEquippedArmor`, `GetEquippedArmorInternalNames`, `GetEquippedArmorInfusions`) do not require Enable.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Equipment::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hook is installed (or already was); otherwise an MMAPI error status.
