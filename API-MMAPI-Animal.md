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

- [[MMAPI::Animal::Enable|API-MMAPI-Animal-Enable]]

### Types And Contexts

- [[MMAPI::Animal::HeartPointsChangedContext|API-MMAPI-Animal-HeartPointsChangedContext]]
- [[MMAPI::Animal::XpValues|API-MMAPI-Animal-XpValues]]

### Hooks

- [[MMAPI::Animal::Hooks::AfterPet|API-MMAPI-Animal-Hooks-AfterPet]]
- [[MMAPI::Animal::Hooks::AfterPutDown|API-MMAPI-Animal-Hooks-AfterPutDown]]
- [[MMAPI::Animal::Hooks::BeforeHeartPointsChange|API-MMAPI-Animal-Hooks-BeforeHeartPointsChange]]

### Functions

- [[MMAPI::Animal::ForEachAnimal|API-MMAPI-Animal-ForEachAnimal]]
- [[MMAPI::Animal::ForEachXpValue|API-MMAPI-Animal-ForEachXpValue]]
- [[MMAPI::Animal::GetAllAnimals|API-MMAPI-Animal-GetAllAnimals]]
- [[MMAPI::Animal::GetAnimalCount|API-MMAPI-Animal-GetAnimalCount]]
- [[MMAPI::Animal::GetHeartPoints|API-MMAPI-Animal-GetHeartPoints]]
- [[MMAPI::Animal::GetXpValue|API-MMAPI-Animal-GetXpValue]]
- [[MMAPI::Animal::GetXpValueOrDefault|API-MMAPI-Animal-GetXpValueOrDefault]]
- [[MMAPI::Animal::HasBeenPet|API-MMAPI-Animal-HasBeenPet]]
- [[MMAPI::Animal::HasEaten|API-MMAPI-Animal-HasEaten]]
- [[MMAPI::Animal::ModifyHeartPoints|API-MMAPI-Animal-ModifyHeartPoints]]
- [[MMAPI::Animal::RingBellIn|API-MMAPI-Animal-RingBellIn]]
- [[MMAPI::Animal::RingBellOut|API-MMAPI-Animal-RingBellOut]]
- [[MMAPI::Animal::SetHasBeenPet|API-MMAPI-Animal-SetHasBeenPet]]
- [[MMAPI::Animal::SetHasEaten|API-MMAPI-Animal-SetHasEaten]]
- [[MMAPI::Animal::SetHeartPoints|API-MMAPI-Animal-SetHeartPoints]]
- [[MMAPI::Animal::SpawnShinyBeads|API-MMAPI-Animal-SpawnShinyBeads]]

