# API: MMAPI::Calendar::ForEachWeekday

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Invokes a callable with every `MMAPI::Calendar::Weekdays` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachWeekday(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Calendar::Weekdays` argument.

## Usage

> Enum: [[MMAPI::Calendar::Weekdays|API-MMAPI-Calendar-Weekdays]]

```cpp
MMAPI::Calendar::ForEachWeekday([](MMAPI::Calendar::Weekdays day)
{
    // ...
});
```

## Notes

`MMAPI::Calendar::WeekdayCount` is the total number of `Weekdays` values and can be used directly when manual iteration is preferred.
