# API: MMAPI::Monster::Ids

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Enum identifying the game's monster types. Pass to monster APIs instead of raw numeric IDs.

## Syntax

```cpp
enum class Ids : int
{
    Barrel            = 0,
    Bat               = 1,
    BatBlue           = 2,
    Cat               = 3,
    CatVoid           = 4,
    Copperclod        = 5,
    Enchantern        = 6,
    EnchanternBlue    = 7,
    Goldclod          = 8,
    GriffinStatue     = 9,
    Ironclod          = 10,
    Mimic             = 11,
    Mistrilclod       = 12,
    Mushroom          = 13,
    MushroomBlue      = 14,
    MushroomGreen     = 15,
    MushroomPurple    = 16,
    RockStack         = 17,
    Rockclod          = 18,
    RockclodBlue      = 19,
    RockclodGreen     = 20,
    RockclodPurple    = 21,
    RockclodRed       = 22,
    Sapling           = 23,
    SaplingBlue       = 24,
    SaplingCool       = 25,
    SaplingOrange     = 26,
    SaplingOrangeMini = 27,
    SaplingPink       = 28,
    SaplingPurple     = 29,
    Silverclod        = 30,
    Spirit            = 31,
    SpiritPurple      = 32,
    Stalagmite        = 33,
    StalagmiteGreen   = 34,
    StalagmitePurple  = 35,
    Tome              = 36
};
```

## Usage

> Enum: [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]

```cpp
MMAPI::Monster::SpawnMonster(Self, Other, 200, 160, MMAPI::Monster::Ids::BatBlue);
```
