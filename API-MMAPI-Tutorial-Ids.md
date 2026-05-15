# API: MMAPI::Tutorial::Ids

> [[API Reference|API-Reference]] / [[MMAPI::Tutorial|API-MMAPI-Tutorial]]

Represents the known Fields of Mistria tutorial popup IDs.

## Syntax

```cpp
enum class Ids : int
{
    AnimalSpriteStatue   = 0,
    ApiariesTerrariums   = 1,
    Blacksmithing        = 2,
    Cooking              = 3,
    Crafting             = 4,
    DarkMines            = 5,
    Dates                = 6,
    DragonsBreathSpell   = 7,
    ElsieGossip          = 8,
    Farming              = 9,
    Fishing              = 10,
    LavaCaves            = 11,
    LostAndFound         = 12,
    Magic                = 13,
    Milling              = 14,
    Mines                = 15,
    Mistmare             = 16,
    Museum               = 17,
    Pets                 = 18,
    Ranching             = 19,
    SacredLight          = 20,
    SkillPerks           = 21,
    SpringFestival       = 22,
    TeleportationChalice = 23,
    VoidSight            = 24,
    WaterSpriteStatue    = 25
};

inline constexpr int IdCount = 26;
```

## Usage

Pass an `Ids` value to tutorial APIs instead of using the internal numeric ID directly.

> Enum: [[MMAPI::Tutorial::Ids|API-MMAPI-Tutorial-Ids]]

```cpp
MMAPI::Tutorial::Spawn(MMAPI::Tutorial::Ids::Fishing);
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal tutorial ID when calling the game.
