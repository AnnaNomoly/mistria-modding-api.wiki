# API: MMAPI::Weather::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Invokes a callable with every `MMAPI::Weather::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Weather::Ids` argument.

## Usage

> Enum: [[MMAPI::Weather::Ids|API-MMAPI-Weather-Ids]]

```cpp
MMAPI::Weather::ForEachId([](MMAPI::Weather::Ids weather)
{
    if (MMAPI::Weather::IsWeather(weather))
        // ...
});
```

## Notes

`MMAPI::Weather::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
