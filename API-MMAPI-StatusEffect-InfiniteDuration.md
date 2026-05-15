# API: MMAPI::StatusEffect::InfiniteDuration

> [[API Reference|API-Reference]] / [[MMAPI::StatusEffect|API-MMAPI-StatusEffect]]

Represents the game's special infinite duration value.

## Syntax

```cpp
inline constexpr int InfiniteDuration = 2147483647;
```

## Usage

Use `MMAPI::StatusEffect::InfiniteDuration` when working with lower-level status effect registration code that expects the game's infinite status effect duration sentinel.
```cpp
int finish = MMAPI::StatusEffect::InfiniteDuration;
```
> [!TIP]
> Most users should call `MMAPI::StatusEffect::RegisterPersistent`, which uses this value internally.
