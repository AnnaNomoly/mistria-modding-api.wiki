# API: MMAPI::Monster::States::Shroom

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for shroom-category monsters.

## Syntax

```cpp
enum class Shroom : int
{
    Idle,
    Acknowledgment,
    Walk,
    WindupSlide,
    Windup,
    Attack,
    Tired,
    Shell,
    Wiggle,
    WiggleExit,
    Dying,
    Explode
};
```

## Usage

> Enum: [[MMAPI::Monster::States::Shroom|API-MMAPI-Monster-States-Shroom]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Shroom::Attack))
{
    MMAPI::Log::Info("Shroom is attacking.");
}
```
