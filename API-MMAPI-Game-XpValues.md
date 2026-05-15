# API: MMAPI::Game::XpValues

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Represents the known Fields of Mistria XP value keys.

The enum values match the named entries in `global_instance.__xp_values`.

## Syntax

```cpp
enum class XpValues : int
{
    BreakDigSpot     = 0,
    CatchGiantFish   = 1,
    CatchLargeFish   = 2,
    CatchMediumFish  = 3,
    CatchSmallFish   = 4,
    HarvestCrop      = 5,
    HarvestDiveSpot  = 6,
    IdentifyArtifact = 7,
    PlantSeed        = 8,
    TillDirt         = 9,
    WaterDirt        = 10
};
```

## Usage

Pass an `XpValues` value to `MMAPI::Game::GetXpValue`.

> Enum: [[MMAPI::Game::XpValues|API-MMAPI-Game-XpValues]]

```cpp
YYTK::RValue xp = MMAPI::Game::GetXpValue(MMAPI::Game::XpValues::BreakDigSpot);
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal `__xp_values` key.
