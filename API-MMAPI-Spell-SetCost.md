# API: MMAPI::Spell::SetCost

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Sets the mana cost for a spell.

## Syntax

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

```cpp
MMAPI::Spell::SetCost(MMAPI::Spell::Ids::Growth, 2);
```

## Return Value

This function does not return a value. Values below `0` are clamped to `0`.
