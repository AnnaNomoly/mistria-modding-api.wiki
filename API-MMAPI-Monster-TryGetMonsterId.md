# API: MMAPI::Monster::TryGetMonsterId

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Returns the `MMAPI::Monster::Ids` value for a live monster instance.

## Syntax

```cpp
std::optional<MMAPI::Monster::Ids> TryGetMonsterId(YYTK::CInstance* monster);
```

## Return Value

Returns the monster id, or `std::nullopt` if the instance is null, the field is absent, the value is not numeric, or the value is outside [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]].
