# API: MMAPI::Monster::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Invokes a callable with every `MMAPI::Monster::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Monster::Ids` argument.

## Usage

> Enum: [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]

```cpp
MMAPI::Monster::ForEachId([](MMAPI::Monster::Ids monster)
{
    // ...
});
```

## Notes

`MMAPI::Monster::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
