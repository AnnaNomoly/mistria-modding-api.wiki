# API: MMAPI::Monster::States::Clod

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for clod-category monsters.

## Syntax

```cpp
enum class Clod : int
{
    Idle,
    Acknowledgment,
    Walk,
    Windup,
    Attack,
    Tired,
    Hurt,
    Dying,
    Flying
};
```

## Usage

> Enum: [[MMAPI::Monster::States::Clod|API-MMAPI-Monster-States-Clod]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Clod::Hurt))
{
    MMAPI::Log::Info("Clod is hurt.");
}
```
