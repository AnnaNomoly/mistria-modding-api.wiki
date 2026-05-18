# API: MMAPI::Pet::Kinds

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Represents pet kinds.

## Syntax

```cpp
enum class Kinds : int
{
    Cat     = 0,
    Dog     = 1,
    Sapling = 2
};

inline constexpr int KindCount = 3;
```

## Notes

`Sapling` is the Friend Shaped perk monster-skin variant, not a third species peer to cats and dogs.
