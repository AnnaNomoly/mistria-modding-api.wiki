# API: MMAPI::StatusEffect::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Invokes a callable with every `MMAPI::StatusEffect::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::StatusEffect::Ids` argument.

## Usage

> Enum: [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]

```cpp
MMAPI::StatusEffect::ForEachId([](MMAPI::StatusEffect::Ids status)
{
    // ...
});
```

## Notes

`MMAPI::StatusEffect::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
