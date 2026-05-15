# API: MMAPI::Monster::States::Barrel

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for barrel-category monsters.

## Syntax

```cpp
enum class Barrel : int
{
    Idle,
    Priming,
    Swelling
};
```

## Usage

> Enum: [[MMAPI::Monster::States::Barrel|API-MMAPI-Monster-States-Barrel]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Barrel::Priming))
{
    MMAPI::Log::Info("Barrel is priming.");
}
```
