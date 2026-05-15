# API: MMAPI::Location::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Invokes a callable with every `MMAPI::Location::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Location::Ids` argument.

## Usage

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
MMAPI::Location::ForEachId([](MMAPI::Location::Ids location)
{
    // ...
});
```

## Notes

`MMAPI::Location::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
