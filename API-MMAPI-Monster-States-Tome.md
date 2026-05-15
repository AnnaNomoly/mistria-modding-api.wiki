# API: MMAPI::Monster::States::Tome

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for tome-category monsters.

## Syntax

```cpp
enum class Tome : int
{
    Acknowledgment,
    Stunned,
    Idle,
    Windup,
    StunAttack,
    Flying,
    Hurt,
    Dying,
    GentleStun
};
```

## Usage

> Enum: [[MMAPI::Monster::States::Tome|API-MMAPI-Monster-States-Tome]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Tome::Stunned))
{
    MMAPI::Log::Info("Tome is stunned.");
}
```
