# API: MMAPI::Skill::Ids

> [[API Reference|API-Reference]] / [[MMAPI::Skill|API-MMAPI-Skill]]

Represents the known Fields of Mistria player skills that can be passed to MMAPI skill APIs.

The enum values match the ordered `__skill__` array in the game data.

## Syntax

```cpp
enum class Ids : int
{
    Archaeology   = 0,
    Blacksmithing = 1,
    Combat        = 2,
    Cooking       = 3,
    Farming       = 4,
    Fishing       = 5,
    Mining        = 6,
    Ranching      = 7,
    Woodcrafting  = 8
};
```

## Usage

Pass an `Ids` value to skill APIs instead of using the internal numeric ID directly.
> Enum: [[MMAPI::Skill::Ids|API-MMAPI-Skill-Ids]]

```cpp
MMAPI::Skill::GainExperience(
    MMAPI::Skill::Ids::Ranching,
    25.0
);
```
> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal skill ID when calling the game.
