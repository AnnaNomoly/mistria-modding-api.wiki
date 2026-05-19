# API: MMAPI::Monster::TryGetDamage

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Returns the outgoing damage value for a live monster instance.

## Syntax

```cpp
std::optional<double> TryGetDamage(YYTK::CInstance* monster);
```

## Return Value

Returns `monster.config.damage`, or `std::nullopt` if the instance, config, or damage field is unavailable.
