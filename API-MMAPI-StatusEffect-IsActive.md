# API: MMAPI::StatusEffect::IsActive

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Returns whether Ari currently has a status effect active.

## Syntax

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
bool IsActive(MMAPI::StatusEffect::Ids status_effect);
```

## Parameters

#### status_effect

The status effect to check.

## Usage

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
if (MMAPI::StatusEffect::IsActive(MMAPI::StatusEffect::Ids::Speedy))
{
    MMAPI::Log::Info("Speedy is active.");
}
```

## Return Value

`true` if the status effect is active; otherwise `false`.
