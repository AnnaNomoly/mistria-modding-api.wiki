# API: MMAPI::StatusEffect::RegisterPersistent

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Registers a persistent status effect on Ari.

## Syntax

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
bool RegisterPersistent(MMAPI::StatusEffect::Ids status_effect);
```

## Parameters

#### status_effect

The status effect to register. Use one of the values from `MMAPI::StatusEffect::Ids`. The amount applied is the canonical default for the chosen effect, MMAPI handles it automatically.

## Usage

Use this for effects that remain active until the game or mod cancels them.

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
MMAPI::StatusEffect::RegisterPersistent(MMAPI::StatusEffect::Ids::Fairy);
MMAPI::StatusEffect::RegisterPersistent(MMAPI::StatusEffect::Ids::FireSword);
```

> [!IMPORTANT]
> Requires `MMAPI::StatusEffect::Enable()` to have been called.

## Return Value

`true` if the effect was registered, `false` if the required context is unavailable (typically because `MMAPI::StatusEffect::Enable()` has not been called).
