# API: MMAPI::StatusEffect::RegisterForDuration

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Registers a status effect on Ari for a fixed duration.

## Syntax

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
bool RegisterForDuration(
    MMAPI::StatusEffect::Ids status_effect,
    int                      duration
);
```

## Parameters

#### status_effect

The status effect to register. Use one of the values from `MMAPI::StatusEffect::Ids`. The amount applied is the canonical default for the chosen effect, MMAPI handles it automatically.

#### duration

The duration of the status effect in unified game-time seconds.

## Usage

Use this for effects that expire after a known amount of game time.

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
MMAPI::StatusEffect::RegisterForDuration(MMAPI::StatusEffect::Ids::MineTime, 900);
MMAPI::StatusEffect::RegisterForDuration(MMAPI::StatusEffect::Ids::SacredLight, 18000);
```

> [!TIP]
> MMAPI reads the current unified game time and calculates the start and finish values for you.

> [!IMPORTANT]
> Requires `MMAPI::StatusEffect::Enable()` to have been called. (`StatusEffect::Enable()` cascades to `Calendar::Enable()` for the unified time context.)

## Return Value

`true` if the effect was registered, `false` if the required context is unavailable (typically because `MMAPI::StatusEffect::Enable()` has not been called).
