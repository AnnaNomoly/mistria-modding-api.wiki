# API: MMAPI::Calendar::ForEachSeason

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Invokes a callable with every `MMAPI::Calendar::Seasons` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachSeason(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Calendar::Seasons` argument.

## Usage

> Enum: [[MMAPI::Calendar::Seasons|API-MMAPI-Calendar-Seasons]]

```cpp
MMAPI::Calendar::ForEachSeason([](MMAPI::Calendar::Seasons season)
{
    // ...
});
```

## Notes

`MMAPI::Calendar::SeasonCount` is the total number of `Seasons` values and can be used directly when manual iteration is preferred.
