# API: MMAPI::StatusEffect::Cancel

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Cancels an active status effect on Ari.

## Syntax

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
void Cancel(MMAPI::StatusEffect::Ids status_effect);
```

## Parameters

#### status_effect

The status effect to cancel. Use one of the values from `MMAPI::StatusEffect::Ids`.

## Usage

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
MMAPI::StatusEffect::Cancel(MMAPI::StatusEffect::Ids::Fairy);
```

> [!TIP]
> See [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]] for the full list of supported status effects.

> [!IMPORTANT]
> Requires `MMAPI::StatusEffect::Enable()` to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, the function silently no-ops.
