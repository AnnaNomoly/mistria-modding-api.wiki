# API: MMAPI::Monster::States::Cat

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for cat-category monsters.

## Syntax

```cpp
enum class Cat : int
{
    Idle,
    Acknowledgment,
    Walk,
    Windup,
    Attack,
    Tired,
    Petrified,
    Hurt,
    Dying
};
```

## Usage

> Enum: [[MMAPI::Monster::States::Cat|API-MMAPI-Monster-States-Cat]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Cat::Petrified))
{
    MMAPI::Log::Info("Cat is petrified.");
}
```
