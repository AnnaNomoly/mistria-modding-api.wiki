# API: MMAPI::NPC

Contains NPC identifiers, gift and friendship helpers, and NPC hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::NPC::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::NPC::Enable`](API-MMAPI-NPC-Enable.md)

### Types And Contexts

- [`MMAPI::NPC::FindBlipNoiseContext`](API-MMAPI-NPC-FindBlipNoiseContext.md)
- [`MMAPI::NPC::HeartPointsChangedContext`](API-MMAPI-NPC-HeartPointsChangedContext.md)
- [`MMAPI::NPC::Ids`](API-MMAPI-NPC-Ids.md)

### Hooks

- [`MMAPI::NPC::Hooks::AfterFindBlipNoise`](API-MMAPI-NPC-Hooks-AfterFindBlipNoise.md)
- [`MMAPI::NPC::Hooks::BeforeHeartPointsChange`](API-MMAPI-NPC-Hooks-BeforeHeartPointsChange.md)
- [`MMAPI::NPC::Hooks::BeforeReceiveGift`](API-MMAPI-NPC-Hooks-BeforeReceiveGift.md)

### Functions

- [`MMAPI::NPC::ForEachId`](API-MMAPI-NPC-ForEachId.md)
- [`MMAPI::NPC::GetData`](API-MMAPI-NPC-GetData.md)
- [`MMAPI::NPC::GetHeartPoints`](API-MMAPI-NPC-GetHeartPoints.md)
- [`MMAPI::NPC::GetId`](API-MMAPI-NPC-GetId.md)
- [`MMAPI::NPC::GetLikedGifts`](API-MMAPI-NPC-GetLikedGifts.md)
- [`MMAPI::NPC::GetLovedGifts`](API-MMAPI-NPC-GetLovedGifts.md)
- [`MMAPI::NPC::KnowsGiftPreference`](API-MMAPI-NPC-KnowsGiftPreference.md)
- [`MMAPI::NPC::LearnGiftPreference`](API-MMAPI-NPC-LearnGiftPreference.md)
- [`MMAPI::NPC::LikesGift`](API-MMAPI-NPC-LikesGift.md)
- [`MMAPI::NPC::LovesGift`](API-MMAPI-NPC-LovesGift.md)
- [`MMAPI::NPC::ModifyHeartPoints`](API-MMAPI-NPC-ModifyHeartPoints.md)
- [`MMAPI::NPC::SetHeartPoints`](API-MMAPI-NPC-SetHeartPoints.md)

