# API: MMAPI::Pet

Contains helpers and hooks for the player's pet singleton.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Pet::Enable()` before registering pet hooks. Hook registration enables the namespace automatically.

Most read/write helpers access `globalInstance.__pet` directly and return fallback values when the pet has not been acquired yet.

## Pages

### Setup

- [[MMAPI::Pet::Enable|API-MMAPI-Pet-Enable]]

### Types And Contexts

- [[MMAPI::Pet::HeartPointsChangedContext|API-MMAPI-Pet-HeartPointsChangedContext]]
- [[MMAPI::Pet::Initializations|API-MMAPI-Pet-Initializations]]
- [[MMAPI::Pet::Jobs|API-MMAPI-Pet-Jobs]]
- [[MMAPI::Pet::Kinds|API-MMAPI-Pet-Kinds]]
- [[MMAPI::Pet::Managements|API-MMAPI-Pet-Managements]]
- [[MMAPI::Pet::PettingKinds|API-MMAPI-Pet-PettingKinds]]

### Hooks

- [[MMAPI::Pet::Hooks::AfterFeed|API-MMAPI-Pet-Hooks-AfterFeed]]
- [[MMAPI::Pet::Hooks::AfterPet|API-MMAPI-Pet-Hooks-AfterPet]]
- [[MMAPI::Pet::Hooks::AfterRoomStart|API-MMAPI-Pet-Hooks-AfterRoomStart]]
- [[MMAPI::Pet::Hooks::BeforeHeartPointsChange|API-MMAPI-Pet-Hooks-BeforeHeartPointsChange]]
- [[MMAPI::Pet::Hooks::OnTimeUpdate|API-MMAPI-Pet-Hooks-OnTimeUpdate]]

### Functions

- [[MMAPI::Pet::GetData|API-MMAPI-Pet-GetData]]
- [[MMAPI::Pet::GetHeartPoints|API-MMAPI-Pet-GetHeartPoints]]
- [[MMAPI::Pet::GetJob|API-MMAPI-Pet-GetJob]]
- [[MMAPI::Pet::GetKind|API-MMAPI-Pet-GetKind]]
- [[MMAPI::Pet::GetLocation|API-MMAPI-Pet-GetLocation]]
- [[MMAPI::Pet::GetManagement|API-MMAPI-Pet-GetManagement]]
- [[MMAPI::Pet::GetName|API-MMAPI-Pet-GetName]]
- [[MMAPI::Pet::GetVariant|API-MMAPI-Pet-GetVariant]]
- [[MMAPI::Pet::HasBeenPatToday|API-MMAPI-Pet-HasBeenPatToday]]
- [[MMAPI::Pet::HasEatenToday|API-MMAPI-Pet-HasEatenToday]]
- [[MMAPI::Pet::IsAcquired|API-MMAPI-Pet-IsAcquired]]
- [[MMAPI::Pet::IsBaby|API-MMAPI-Pet-IsBaby]]
- [[MMAPI::Pet::IsHome|API-MMAPI-Pet-IsHome]]
- [[MMAPI::Pet::IsJobActive|API-MMAPI-Pet-IsJobActive]]
- [[MMAPI::Pet::IsKindUnlocked|API-MMAPI-Pet-IsKindUnlocked]]
- [[MMAPI::Pet::ModifyHeartPoints|API-MMAPI-Pet-ModifyHeartPoints]]
- [[MMAPI::Pet::SetHasBeenPatToday|API-MMAPI-Pet-SetHasBeenPatToday]]
- [[MMAPI::Pet::SetHasEatenToday|API-MMAPI-Pet-SetHasEatenToday]]
- [[MMAPI::Pet::SetHeartPoints|API-MMAPI-Pet-SetHeartPoints]]
- [[MMAPI::Pet::SetJob|API-MMAPI-Pet-SetJob]]
- [[MMAPI::Pet::SetManagement|API-MMAPI-Pet-SetManagement]]
