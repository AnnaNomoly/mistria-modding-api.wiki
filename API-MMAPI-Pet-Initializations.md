# API: MMAPI::Pet::Initializations

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Represents how the pet entered its current room or state at scene setup.

## Syntax

```cpp
enum class Initializations : int
{
    Normal       = 0,
    Bed          = 1,
    Held         = 2,
    EatDish      = 3,
    EnterViaDoor = 4,
    DoJob        = 5,
    Cutscene     = 6
};

inline constexpr int InitializationCount = 7;
```
