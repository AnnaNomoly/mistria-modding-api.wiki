# API: MMAPI::Monster::States::Mite

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for mite-category monsters.

## Syntax

```cpp
enum class Mite : int
{
    Idle,
    Walk,
    Windup,
    Attack,
    Tired,
    Flee,
    Hurt,
    Dying
};
```

## Usage

> Enum: [[MMAPI::Monster::States::Mite|API-MMAPI-Monster-States-Mite]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Mite::Flee))
{
    MMAPI::Log::Info("Mite is fleeing.");
}
```
