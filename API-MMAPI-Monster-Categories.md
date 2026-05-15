# API: MMAPI::Monster::Categories

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents monster category groups used by the game's per-category state arrays.

## Syntax

```cpp
enum class Categories : int
{
    Shroom     = 0,
    Clod       = 1,
    Sap        = 2,
    Enchantern = 3,
    Mite       = 4,
    Bat        = 5,
    Mimic      = 6,
    Spirit     = 7,
    Cat        = 8,
    Barrel     = 9,
    RockStack  = 10,
    Statue     = 11,
    Tome       = 12
};
```

## Notes

Each category corresponds to one of the game's category state arrays, such as `globalInstance.__mite_state__`.
