# API: MMAPI::Pet::Managements

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Represents the pet's scheduled time-of-day management slot.

## Syntax

```cpp
enum class Managements : int
{
    Morning   = 0,
    Afternoon = 1,
    Night     = 2
};

inline constexpr int ManagementCount = 3;
```
