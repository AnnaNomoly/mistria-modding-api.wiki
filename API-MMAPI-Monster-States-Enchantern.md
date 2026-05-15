# API: MMAPI::Monster::States::Enchantern

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for enchantern-category monsters.

## Syntax

```cpp
enum class Enchantern : int
{
    Idle,
    Acknowledgment,
    FlickerOn,
    Charge,
    Flee,
    GoHome,
    Hurt,
    Dying
};
```

## Usage

> Enum: [[MMAPI::Monster::States::Enchantern|API-MMAPI-Monster-States-Enchantern]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Enchantern::Charge))
{
    MMAPI::Log::Info("Enchantern is charging.");
}
```
