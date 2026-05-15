# API: MMAPI::Animal::GetXpValueOrDefault

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Gets an animal XP value from `global_instance.__animal_xp`, falling back to a caller-provided default if unavailable.

## Syntax

> Enum: [[MMAPI::Animal::XpValues|API-MMAPI-Animal-XpValues]]

```cpp
int GetXpValueOrDefault(MMAPI::Animal::XpValues xp_value, int default_value);
```

## Parameters

#### xp_value

The animal XP value to read.

#### default_value

The value to return if the game data cannot be read.

## Usage

> Enums: [[MMAPI::Animal::XpValues|API-MMAPI-Animal-XpValues]], [[MMAPI::Skill::Ids|API-MMAPI-Skill-Ids]]

```cpp
int pet_xp = MMAPI::Animal::GetXpValueOrDefault(MMAPI::Animal::XpValues::Pet, 2);
MMAPI::Skill::GainExperience(MMAPI::Skill::Ids::Ranching, pet_xp);
```

## Return Value

Returns the animal XP value, or `default_value` if unavailable.
