# API: MMAPI::Monster::HasConfig

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Returns whether a live monster instance has a `config` struct.

## Syntax

```cpp
bool HasConfig(YYTK::CInstance* monster);
```

## Return Value

Returns `true` if `monster.config` exists; otherwise `false`.
