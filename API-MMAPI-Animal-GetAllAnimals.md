# API: MMAPI::Animal::GetAllAnimals

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Returns the game's array-like collection of all player animals.

## Syntax

```cpp
YYTK::RValue GetAllAnimals();
```

## Usage

```cpp
YYTK::RValue animals = MMAPI::Animal::GetAllAnimals();
YYTK::RValue buffer = animals.GetMember("__buffer");
```

## Return Value

Returns the collection as a `YYTK::RValue`, or an undefined value if the required Ari context is unavailable.
