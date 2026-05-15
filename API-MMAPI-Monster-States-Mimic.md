# API: MMAPI::Monster::States::Mimic

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for mimic-category monsters.

## Syntax

```cpp
enum class Mimic : int
{
    Idle,
    Attack,
    Hurt,
    Gobble,
    Dying,
    Fade
};
```

## Usage

> Enum: [[MMAPI::Monster::States::Mimic|API-MMAPI-Monster-States-Mimic]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Mimic::Gobble))
{
    MMAPI::Log::Info("Mimic is gobbling.");
}
```
