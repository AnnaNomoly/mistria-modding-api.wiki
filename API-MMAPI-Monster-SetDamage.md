# API: MMAPI::Monster::SetDamage

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Sets the outgoing damage value for a live monster instance.

## Syntax

```cpp
bool SetDamage(YYTK::CInstance* monster, double value);
```

## Return Value

Returns `true` if `monster.config.damage` was written; otherwise `false`.
