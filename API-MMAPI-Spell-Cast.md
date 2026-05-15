# API: MMAPI::Spell::Cast

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Casts the given spell as Ari.

## Syntax

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
void Cast(MMAPI::Spell::Ids spell);
```

## Parameters

`spell`
: The spell to cast. See [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]].

## Usage

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
MMAPI::Spell::Cast(MMAPI::Spell::Ids::FireBreath);
```

> [!IMPORTANT]
> Requires [[MMAPI::Spell::Enable|API-MMAPI-Spell-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, it silently no-ops.
