# API: MMAPI::Spell::GetCost

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Gets the mana cost for a spell.

## Syntax

```cpp
YYTK::RValue GetCost(MMAPI::Spell::Ids spell);
```

## Parameters

#### spell_id

The spell ID to look up.

## Usage

```cpp
YYTK::RValue fire_breath_cost = MMAPI::Spell::GetCost(MMAPI::Spell::Ids::FireBreath);
```

## Return Value

Returns the spell's `cost` value.
