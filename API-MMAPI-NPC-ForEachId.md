# API: MMAPI::NPC::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Invokes a callable with every `MMAPI::NPC::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::NPC::Ids` argument.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
MMAPI::NPC::ForEachId([](MMAPI::NPC::Ids npc)
{
    // ...
});
```

## Notes

`MMAPI::NPC::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
