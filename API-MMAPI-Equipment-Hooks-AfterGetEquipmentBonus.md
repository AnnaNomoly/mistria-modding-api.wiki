# API: MMAPI::Equipment::Hooks::AfterGetEquipmentBonus

> [[API Reference|API-Reference]] / [[MMAPI::Equipment|API-MMAPI-Equipment]]

Registers a callback that runs after the game's `get_equipment_bonus_from@Ari@Ari` script. The script sums an infusion's bonus across every equipped piece carrying that infusion; the callback lets a mod observe the sum and override it, useful for class-set bonuses, infusion suppression, or forcing a bonus to always contribute.

## Syntax

```cpp
MMAPI::Status AfterGetEquipmentBonus(
    void(*callback)(MMAPI::Equipment::EquipmentBonusContext&)
);
```

## Context

The callback receives [[MMAPI::Equipment::EquipmentBonusContext|API-MMAPI-Equipment-EquipmentBonusContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetInfusion()` | Returns the infusion the game is computing an equipment bonus for. |
| `ctx.GetBonusValue()` | Returns the bonus value the game computed across equipped gear. |
| `ctx.SetBonusValue(value)` | Replaces the bonus value the game receives. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Equipment::EquipmentBonusContext|API-MMAPI-Equipment-EquipmentBonusContext]]. Use `ctx.GetInfusion()` to identify which infusion is being summed, `ctx.GetBonusValue()` to read the game's computed value, and `ctx.SetBonusValue(double)` to override it.

## Usage

> Enum: [[MMAPI::Infusion::Ids|API-MMAPI-Infusion-Ids]]

```cpp
void HandleEquipmentBonus(MMAPI::Equipment::EquipmentBonusContext& ctx)
{
    // Force Leeching to always contribute when the offering is active.
    if (leech_offering_is_active && ctx.GetInfusion() == MMAPI::Infusion::Ids::Leeching)
        ctx.SetBonusValue(1.0);

    // Suppress armor-infusion bonuses on restricted slots.
    if (armor_is_restricted &&
        (ctx.GetInfusion() == MMAPI::Infusion::Ids::Fortified
         || ctx.GetInfusion() == MMAPI::Infusion::Ids::Hasty
         || ctx.GetInfusion() == MMAPI::Infusion::Ids::Tireless))
    {
        ctx.SetBonusValue(0.0);
    }
}

MMAPI::Equipment::Hooks::AfterGetEquipmentBonus(HandleEquipmentBonus);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
