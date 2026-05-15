# API: MMAPI::Spell::Ids

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Represents the known Fields of Mistria spells that can be passed to MMAPI spell APIs.

The enum values match the ordered `__spell__` array in the game data.

## Syntax

```cpp
enum class Ids : int
{
    FireBreath  = 0,
    FullRestore = 1,
    Growth      = 2,
    SacredLight = 3,
    SummonRain  = 4
};
```

## Usage

Pass a `Types` value to spell APIs instead of using the internal numeric ID directly.

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
bool can_cast = MMAPI::Spell::CanCast(MMAPI::Spell::Ids::SummonRain);
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal spell ID when calling the game.
