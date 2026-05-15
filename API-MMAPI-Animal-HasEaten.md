# API: MMAPI::Animal::HasEaten

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Returns whether an animal has eaten today.

## Syntax

```cpp
bool HasEaten(
    YYTK::RValue animal
);
```

## Return Value

Returns `true` if the animal's `has_eaten` field is true; otherwise returns `false`.
