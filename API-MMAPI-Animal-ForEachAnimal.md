# API: MMAPI::Animal::ForEachAnimal

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Invokes a callback for every live player animal.

## Syntax

```cpp
template <typename Fn>
void ForEachAnimal(Fn fn);
```

## Parameters

#### fn

A callable invoked as `fn(animal)` for each live animal. The `animal` argument is a `YYTK::RValue&` for the live animal struct.

## Usage

```cpp
MMAPI::Animal::ForEachAnimal([](YYTK::RValue& animal)
{
    int hearts = MMAPI::Animal::GetHeartPoints(animal);
    MMAPI::Animal::SetHeartPoints(animal, hearts + 1);
});
```

> [!IMPORTANT]
> Requires [[MMAPI::Animal::Enable|API-MMAPI-Animal-Enable]] to have been called.

## Notes

Mutations made through MMAPI animal helpers are visible to the game because the callback receives the live animal struct.
