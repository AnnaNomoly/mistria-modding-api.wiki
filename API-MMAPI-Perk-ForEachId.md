# API: MMAPI::Perk::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::Perk|API-MMAPI-Perk]]

Invokes a callable with every `MMAPI::Perk::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Perk::Ids` argument.

## Usage

> Enum: [[MMAPI::Perk::Ids|API-MMAPI-Perk-Ids]]

```cpp
int active = 0;
MMAPI::Perk::ForEachId([&](MMAPI::Perk::Ids perk)
{
    if (MMAPI::Perk::IsActive(perk))
        ++active;
});
```

## Notes

`MMAPI::Perk::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
