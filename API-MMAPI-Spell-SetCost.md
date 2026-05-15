# API: MMAPI::Spell::SetCost

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Sets the mana cost for a spell.

## Syntax

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
void SetCost(
    MMAPI::Spell::Ids spell,
    int           cost
);
```

## Parameters

#### spell_id

The spell ID to modify.

#### cost

The new mana cost. Values below `0` are clamped to `0`.

## Usage

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
MMAPI::Spell::SetCost(MMAPI::Spell::Ids::Growth, 2);
```

## Return Value

This function does not return a value. Values below `0` are clamped to `0`.
