# API: MMAPI::StatusEffect::GetActive

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Gets Ari's active status effect data for a status effect.

## Syntax

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
YYTK::RValue GetActive(MMAPI::StatusEffect::Ids status_effect);
```

## Parameters

#### status_effect

The status effect to retrieve.

## Usage

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
YYTK::RValue effect = MMAPI::StatusEffect::GetActive(MMAPI::StatusEffect::Ids::Speedy);
if (effect.m_Kind == YYTK::VALUE_OBJECT)
{
    MMAPI::Log::Info("Speedy is active.");
}
```

## Return Value

The active status effect struct, or an undefined `YYTK::RValue` if it is not active.
