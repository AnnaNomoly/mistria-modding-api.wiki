# API: MMAPI::Animal::GetXpValue

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Gets an animal XP value from `global_instance.__animal_xp`.

## Syntax

> Enum: [[MMAPI::Animal::XpValues|API-MMAPI-Animal-XpValues]]

```cpp
YYTK::RValue GetXpValue(MMAPI::Animal::XpValues xp_value);
```

## Parameters

#### xp_value

The animal XP value to read.

## Usage

> Enums: [[MMAPI::Animal::XpValues|API-MMAPI-Animal-XpValues]], [[MMAPI::Skill::Ids|API-MMAPI-Skill-Ids]]

```cpp
YYTK::RValue feed_xp = MMAPI::Animal::GetXpValue(MMAPI::Animal::XpValues::Feed);
if (feed_xp.m_Kind != YYTK::VALUE_UNDEFINED)
{
    MMAPI::Skill::GainExperience(MMAPI::Skill::Ids::Ranching, feed_xp.ToDouble());
}
```

## Return Value

Returns the animal XP value as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the value is unavailable.
