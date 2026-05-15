# API: MMAPI::Monster::States::Bat

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for bat-category monsters.

## Syntax

```cpp
enum class Bat : int
{
    Idle,
    Acknowledgment,
    Walk,
    Windup,
    Attack,
    Hurt,
    Dying,
    Flee
};
```

## Usage

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Bat::Attack))
{
    MMAPI::Log::Info("Bat is attacking.");
}
```
