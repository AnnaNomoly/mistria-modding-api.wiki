# API: MMAPI::StatusEffect::Ids

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Represents the known Fields of Mistria status effects that can be passed to MMAPI status effect functions.

## Syntax

```cpp
enum class Ids : int
{
    Restorative      = 0,
    Speedy           = 1,
    Fairy            = 2,
    GuardiansShield  = 3,
    MineTime         = 4,
    SlimeDash        = 5,
    ShrineBoon       = 6,
    KillHaste        = 7,
    FlameBreath      = 8,
    StackingSpeed    = 9,
    Venomous         = 10,
    VenomSword       = 11,
    Frozen           = 12,
    IceSword         = 13,
    FireSword        = 14,
    SureStrike       = 15,
    SacredLight      = 16
};
```

## Values

| Enum Value | Game ID | Game Status Effect Name |
| ---------- | ----------- | ----------------------- |
| `Restorative` | `0` | `restorative` |
| `Speedy` | `1` | `speedy` |
| `Fairy` | `2` | `fairy` |
| `GuardiansShield` | `3` | `guardians_shield` |
| `MineTime` | `4` | `mine_time` |
| `SlimeDash` | `5` | `slime_dash` |
| `ShrineBoon` | `6` | `shrine_boon` |
| `KillHaste` | `7` | `kill_haste` |
| `FlameBreath` | `8` | `flame_breath` |
| `StackingSpeed` | `9` | `stacking_speed` |
| `Venomous` | `10` | `venomous` |
| `VenomSword` | `11` | `venom_sword` |
| `Frozen` | `12` | `frozen` |
| `IceSword` | `13` | `ice_sword` |
| `FireSword` | `14` | `fire_sword` |
| `SureStrike` | `15` | `sure_strike` |
| `SacredLight` | `16` | `sacred_light` |

## Usage

Pass an `Ids` value to status effect functions instead of using the internal numeric ID directly.
> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
MMAPI::StatusEffect::RegisterPersistent(
    MMAPI::StatusEffect::Ids::FireSword,
    1.25
);

MMAPI::StatusEffect::RegisterForDuration(
    MMAPI::StatusEffect::Ids::MineTime,
    2.0,
    900
);

MMAPI::StatusEffect::Cancel(
    MMAPI::StatusEffect::Ids::FireSword
);
```
> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal status effect ID when calling the game.
