# API: MMAPI::Spell::CanCast

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Checks whether Ari can cast a spell.

## Syntax

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
bool CanCast(MMAPI::Spell::Ids spell);
```

## Parameters

#### spell

The spell to check. Use one of the values from `MMAPI::Spell::Ids`.

## Usage

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
if (MMAPI::Spell::CanCast(MMAPI::Spell::Ids::FireBreath))
{
    MMAPI::Spell::Cast(MMAPI::Spell::Ids::FireBreath);
}
```

> [!TIP]
> See [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]] for the full list of supported spells.

> [!IMPORTANT]
> Requires [[MMAPI::Spell::Enable|API-MMAPI-Spell-Enable]] to have been called.

## Return Value

Returns `true` if Ari can cast the spell. Returns `false` if Ari cannot cast it, or if the required context is unavailable.
