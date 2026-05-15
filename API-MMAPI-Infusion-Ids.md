# API: MMAPI::Infusion::Ids

> [[API Reference|API-Reference]] / [[MMAPI::Infusion|API-MMAPI-Infusion]]

Represents the known Fields of Mistria infusion IDs.

## Syntax

```cpp
enum class Ids : int
{
    Fairy         = 0,
    FireSword     = 1,
    Fortified     = 2,
    Hasty         = 3,
    IceSword      = 4,
    InstantKill   = 5,
    Leeching      = 6,
    Lightweight   = 7,
    Likeable      = 8,
    Loveable      = 9,
    Magical       = 10,
    Quality       = 11,
    Restorative   = 12,
    Sharp         = 13,
    Speedy        = 14,
    StackingSpeed = 15,
    SureStrike    = 16,
    Tireless      = 17,
    VenomSword    = 18
};

inline constexpr int IdCount = 19;
```

## Usage

Pass an `Ids` value to infusion and equipment APIs instead of using the internal numeric ID directly.

> Enum: [[MMAPI::Infusion::Ids|API-MMAPI-Infusion-Ids]]

```cpp
const char* name = MMAPI::Infusion::GetInternalName(MMAPI::Infusion::Ids::Leeching);
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal infusion ID when calling the game.
