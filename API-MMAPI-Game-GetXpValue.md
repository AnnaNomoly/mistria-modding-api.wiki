# API: MMAPI::Game::GetXpValue

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Gets an XP value from `global_instance.__xp_values`.

## Syntax

> Enum: [[MMAPI::Game::XpValues|API-MMAPI-Game-XpValues]]

```cpp
YYTK::RValue GetXpValue(MMAPI::Game::XpValues xp_value);
```

## Parameters

#### xp_value

The XP value to read.

## Usage

> Enums: [[MMAPI::Game::XpValues|API-MMAPI-Game-XpValues]], [[MMAPI::Skill::Ids|API-MMAPI-Skill-Ids]]

```cpp
YYTK::RValue dig_spot_xp = MMAPI::Game::GetXpValue(MMAPI::Game::XpValues::BreakDigSpot);
if (dig_spot_xp.m_Kind != YYTK::VALUE_UNDEFINED)
{
    MMAPI::Skill::GainExperience(MMAPI::Skill::Ids::Archaeology, dig_spot_xp.ToDouble());
}
```

## Return Value

Returns the XP value as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the value is unavailable.
