# API: MMAPI::Animal

Contains helpers and hooks for farm animals.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Animal::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Animal::Enable`](API-MMAPI-Animal-Enable.md)

### Types And Contexts

- [`MMAPI::Animal::HeartPointsChangedContext`](API-MMAPI-Animal-HeartPointsChangedContext.md)
- [`MMAPI::Animal::XpValues`](API-MMAPI-Animal-XpValues.md)

### Hooks

- [`MMAPI::Animal::Hooks::AfterPet`](API-MMAPI-Animal-Hooks-AfterPet.md)
- [`MMAPI::Animal::Hooks::AfterPutDown`](API-MMAPI-Animal-Hooks-AfterPutDown.md)
- [`MMAPI::Animal::Hooks::BeforeHeartPointsChange`](API-MMAPI-Animal-Hooks-BeforeHeartPointsChange.md)

### Functions

- [`MMAPI::Animal::ForEachXpValue`](API-MMAPI-Animal-ForEachXpValue.md)
- [`MMAPI::Animal::GetAllAnimals`](API-MMAPI-Animal-GetAllAnimals.md)
- [`MMAPI::Animal::GetAnimalCount`](API-MMAPI-Animal-GetAnimalCount.md)
- [`MMAPI::Animal::GetHeartPoints`](API-MMAPI-Animal-GetHeartPoints.md)
- [`MMAPI::Animal::GetXpValue`](API-MMAPI-Animal-GetXpValue.md)
- [`MMAPI::Animal::GetXpValueOrDefault`](API-MMAPI-Animal-GetXpValueOrDefault.md)
- [`MMAPI::Animal::HasBeenPet`](API-MMAPI-Animal-HasBeenPet.md)
- [`MMAPI::Animal::HasEaten`](API-MMAPI-Animal-HasEaten.md)
- [`MMAPI::Animal::ModifyHeartPoints`](API-MMAPI-Animal-ModifyHeartPoints.md)
- [`MMAPI::Animal::RingBellIn`](API-MMAPI-Animal-RingBellIn.md)
- [`MMAPI::Animal::RingBellOut`](API-MMAPI-Animal-RingBellOut.md)
- [`MMAPI::Animal::SetHasBeenPet`](API-MMAPI-Animal-SetHasBeenPet.md)
- [`MMAPI::Animal::SetHasEaten`](API-MMAPI-Animal-SetHasEaten.md)
- [`MMAPI::Animal::SetHeartPoints`](API-MMAPI-Animal-SetHeartPoints.md)
- [`MMAPI::Animal::SpawnShinyBeads`](API-MMAPI-Animal-SpawnShinyBeads.md)

