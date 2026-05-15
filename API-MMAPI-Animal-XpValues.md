# API: MMAPI::Animal::XpValues

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Represents the known Fields of Mistria animal XP value keys.

The enum values match the named entries in `global_instance.__animal_xp`.

## Syntax

```cpp
enum class XpValues : int
{
    Breed     = 0,
    Feed      = 1,
    GainHeart = 2,
    GoOutside = 3,
    Pet       = 4
};
```

## Usage

Pass an `XpValues` value to `MMAPI::Animal::GetXpValue`.

> Enum: [[MMAPI::Animal::XpValues|API-MMAPI-Animal-XpValues]]

```cpp
YYTK::RValue xp = MMAPI::Animal::GetXpValue(MMAPI::Animal::XpValues::Feed);
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding internal `__animal_xp` key.
