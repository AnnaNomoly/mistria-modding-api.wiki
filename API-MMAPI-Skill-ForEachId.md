# API: MMAPI::Skill::ForEachId

> [[API Reference|API-Reference]] / [[MMAPI::Skill|API-MMAPI-Skill]]

Invokes a callable with every `MMAPI::Skill::Ids` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachId(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Skill::Ids` argument.

## Usage

> Enum: [[MMAPI::Skill::Ids|API-MMAPI-Skill-Ids]]

```cpp
MMAPI::Skill::ForEachId([](MMAPI::Skill::Ids skill)
{
    MMAPI::Skill::GainExperience(skill, 1.0);
});
```

## Notes

`MMAPI::Skill::IdCount` is the total number of `Ids` values and can be used directly when manual iteration is preferred.
