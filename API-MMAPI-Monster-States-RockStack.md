# API: MMAPI::Monster::States::RockStack

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for rock-stack-category monsters.

## Syntax

```cpp
enum class RockStack : int
{
    Idle,
    Acknowledgment,
    Walk,
    Windup,
    Hurt,
    Launching,
    Catching,
    Dying,
    Hopping
};
```

## Usage

> Enum: [[MMAPI::Monster::States::RockStack|API-MMAPI-Monster-States-RockStack]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::RockStack::Launching))
{
    MMAPI::Log::Info("Rock stack is launching.");
}
```
