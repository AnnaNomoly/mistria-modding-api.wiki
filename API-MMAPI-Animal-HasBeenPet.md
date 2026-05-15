# API: MMAPI::Animal::HasBeenPet

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Returns whether an animal has been pet today.

## Syntax

```cpp
bool HasBeenPet(
    YYTK::RValue animal
);
```

## Return Value

Returns `true` if the animal's `has_been_pat` field is true; otherwise returns `false`.
