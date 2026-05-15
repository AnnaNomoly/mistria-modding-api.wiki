# API: MMAPI::Tutorial::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::Tutorial|API-MMAPI-Tutorial]]

Invokes a callable with every `MMAPI::Tutorial::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Tutorial::Ids` argument.

## Usage

> Enum: [[MMAPI::Tutorial::Ids|API-MMAPI-Tutorial-Ids]]

```cpp
MMAPI::Tutorial::ForEachId([](MMAPI::Tutorial::Ids tutorial)
{
    if (!MMAPI::Tutorial::HasSeen(tutorial))
        MMAPI::Tutorial::Spawn(tutorial);
});
```

## Notes

`MMAPI::Tutorial::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
