# API: MMAPI::Monster::States::Sap

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for sap-category monsters.

## Syntax

```cpp
enum class Sap : int
{
    Idle,
    Acknowledgment,
    Walk,
    Windup,
    Attack,
    Tired,
    Hurt,
    Dying,
    Splitting
};
```

## Usage

> Enum: [[MMAPI::Monster::States::Sap|API-MMAPI-Monster-States-Sap]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Sap::Splitting))
{
    MMAPI::Log::Info("Sap is splitting.");
}
```
