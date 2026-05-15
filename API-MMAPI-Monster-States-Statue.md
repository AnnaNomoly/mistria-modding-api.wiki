# API: MMAPI::Monster::States::Statue

Namespace: [[MMAPI::Monster|API-MMAPI-Monster]]

Represents states for statue-category monsters.

## Syntax

```cpp
enum class Statue : int
{
    Acknowledgment,
    Idle,
    Chase,
    Tumbling,
    Dying
};
```

## Usage

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Statue::Chase))
{
    MMAPI::Log::Info("Statue is chasing.");
}
```
