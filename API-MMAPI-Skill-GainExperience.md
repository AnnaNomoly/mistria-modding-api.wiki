# API: MMAPI::Skill::GainExperience

> [[API Reference|API-Reference]] / [[MMAPI::Skill|API-MMAPI-Skill]]

Adds experience to one of Ari's player skills.

## Syntax

> Enum: [[MMAPI::Skill::Ids|API-MMAPI-Skill-Ids]]

```cpp
void GainExperience(
    MMAPI::Skill::Ids skill,
    double        experience
);
```

## Parameters

#### skill

The player skill to receive experience. Use one of the values from `MMAPI::Skill::Ids`.

#### experience

The amount of experience to add.

## Usage

Use the `MMAPI::Skill::Ids` enum instead of passing a raw skill ID.
> Enum: [[MMAPI::Skill::Ids|API-MMAPI-Skill-Ids]]

```cpp
MMAPI::Skill::GainExperience(
    MMAPI::Skill::Ids::Ranching,
    10.0
);
```
> [!TIP]
> See [[MMAPI::Skill::Ids|API-MMAPI-Skill-Ids]] for the full list of supported player skills.

> [!IMPORTANT]
> Requires [[MMAPI::Skill::Enable|API-MMAPI-Skill-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, it returns without adding experience.
