# API: MMAPI::Infusion::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::Infusion|API-MMAPI-Infusion]]

Invokes a callable with every `MMAPI::Infusion::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Infusion::Ids` argument.

## Usage

> Enum: [[MMAPI::Infusion::Ids|API-MMAPI-Infusion-Ids]]

```cpp
MMAPI::Infusion::ForEachId([](MMAPI::Infusion::Ids infusion)
{
    // ...
});
```

## Notes

`MMAPI::Infusion::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
