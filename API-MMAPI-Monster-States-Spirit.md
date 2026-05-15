# API: MMAPI::Monster::States::Spirit

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for spirit-category monsters.

## Syntax

```cpp
enum class Spirit : int
{
    Idle,
    Teleport,
    Windup,
    Attack,
    Tired,
    Hurt,
    Dying,
    Acknowledgment,
    Recovery
};
```

## Usage

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Spirit::Teleport))
{
    MMAPI::Log::Info("Spirit is teleporting.");
}
```
