# API: MMAPI::Animal::GetAnimalCount

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Returns the number of player animals.

## Syntax

```cpp
int GetAnimalCount();
```

## Usage

```cpp
int animal_count = MMAPI::Animal::GetAnimalCount();
```

## Return Value

Returns the number of animals, or `0` if the animal collection cannot be read.
