# API: MMAPI::Animal::GetAnimalCount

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
