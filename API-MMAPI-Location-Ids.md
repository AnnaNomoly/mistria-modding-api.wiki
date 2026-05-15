# API: MMAPI::Location::Ids

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Represents the known Fields of Mistria locations that can be passed to MMAPI location APIs.

## Syntax

```cpp
enum class Ids : int
{
    AbandonedMines          = 0,
    AbandonedPit            = 1,
    AdelinesBedroom         = 2,
    AdelinesOffice          = 3,
    Aldaria                 = 4,
    BalorsRoom              = 5,
    Bathhouse               = 6,
    BathhouseBath           = 7,
    BathhouseBedroom        = 8,
    BathhouseChangeRoom     = 9,
    Beach                   = 10,
    BeachSecret             = 11,
    BlacksmithRoomLeft      = 12,
    BlacksmithRoomRight     = 13,
    BlacksmithStore         = 14,
    CaldarusHouse           = 15,
    CelinesRoom             = 16,
    ClinicB1                = 17,
    ClinicF1                = 18,
    ClinicF2                = 19,
    DeepWoods               = 20,
    DellsBedroom            = 21,
    DragonswornGlade        = 22,
    Dungeon                 = 23,
    EarthSeal               = 24,
    EasternRoad             = 25,
    EilandsBedroom          = 26,
    EilandsOffice           = 27,
    ElsiesBedroom           = 28,
    ErrolsBedroom           = 29,
    Farm                    = 30,
    FireSeal                = 31,
    GeneralStoreHome        = 32,
    GeneralStoreStore       = 33,
    HaydensBedroom          = 34,
    HaydensFarm             = 35,
    HaydensHouse            = 36,
    HoltAndNorasBedroom     = 37,
    Inn                     = 38,
    JoAndHemlocksRoom       = 39,
    LandensHouseF1          = 40,
    LandensHouseF2          = 41,
    LargeBarn               = 42,
    LargeCoop               = 43,
    LargeGreenhouse         = 44,
    LucsRoom                = 45,
    ManorHouseDiningRoom    = 46,
    ManorHouseEntry         = 47,
    MaplesRoom              = 48,
    MediumBarn              = 49,
    MediumCoop              = 50,
    Mill                    = 51,
    MinesEntry              = 52,
    MuseumEntry             = 53,
    Narrows                 = 54,
    NarrowsSecret           = 55,
    PlayerHome              = 56,
    PlayerHomeEast          = 57,
    PlayerHomeNorth         = 58,
    PlayerHomeUpperCentral  = 59,
    PlayerHomeUpperEast     = 60,
    PlayerHomeUpperWest     = 61,
    PlayerHomeWest          = 62,
    PriestessQuarters       = 63,
    ReinasRoom              = 64,
    RuinsSeal               = 65,
    SeridiasChamber         = 66,
    SeridiasHouse           = 67,
    SeridiasHouseBack       = 68,
    SmallBarn               = 69,
    SmallCoop               = 70,
    SmallGreenhouse         = 71,
    Summit                  = 72,
    TerithiasHouse          = 73,
    Town                    = 74,
    VoidSeal                = 75,
    WaterSeal               = 76,
    WesternRuins            = 77
};
```

## Usage

Pass an `Ids` value to location APIs instead of using the internal numeric ID directly.
> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
MMAPI::Location::TeleportAri(
    MMAPI::Location::Ids::Beach,
    320,
    180
);
```
> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal location ID when calling the game.
