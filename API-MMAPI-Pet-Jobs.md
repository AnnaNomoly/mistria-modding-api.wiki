# API: MMAPI::Pet::Jobs

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Represents pet job assignments.

## Syntax

```cpp
enum class Jobs : int
{
    None        = 0,
    Wood        = 1,
    Stone       = 2,
    Forageables = 3
};

inline constexpr int JobCount = 4;
```
