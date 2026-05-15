# API: MMAPI::Spell::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Invokes a callable with every `MMAPI::Spell::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Spell::Ids` argument.

## Usage

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
MMAPI::Spell::ForEachId([](MMAPI::Spell::Ids spell)
{
    MMAPI::Spell::SetCost(spell, 0);
});
```

## Notes

`MMAPI::Spell::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
