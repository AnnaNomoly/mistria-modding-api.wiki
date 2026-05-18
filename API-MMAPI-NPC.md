# API: MMAPI::NPC

Contains NPC identifiers, gift, friendship, location, activity helpers, and NPC hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::NPC::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [[MMAPI::NPC::Enable|API-MMAPI-NPC-Enable]]

### Types And Contexts

- [[MMAPI::NPC::AfterActivityChangeContext|API-MMAPI-NPC-AfterActivityChangeContext]]
- [[MMAPI::NPC::BeforeActivityChangeContext|API-MMAPI-NPC-BeforeActivityChangeContext]]
- [[MMAPI::NPC::FindBlipNoiseContext|API-MMAPI-NPC-FindBlipNoiseContext]]
- [[MMAPI::NPC::HeartPointsChangedContext|API-MMAPI-NPC-HeartPointsChangedContext]]
- [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

### Hooks

- [[MMAPI::NPC::Hooks::AfterActivityChange|API-MMAPI-NPC-Hooks-AfterActivityChange]]
- [[MMAPI::NPC::Hooks::AfterFindBlipNoise|API-MMAPI-NPC-Hooks-AfterFindBlipNoise]]
- [[MMAPI::NPC::Hooks::BeforeActivityChange|API-MMAPI-NPC-Hooks-BeforeActivityChange]]
- [[MMAPI::NPC::Hooks::BeforeHeartPointsChange|API-MMAPI-NPC-Hooks-BeforeHeartPointsChange]]
- [[MMAPI::NPC::Hooks::BeforeReceiveGift|API-MMAPI-NPC-Hooks-BeforeReceiveGift]]

### Functions

- [[MMAPI::NPC::ForEachId|API-MMAPI-NPC-ForEachId]]
- [[MMAPI::NPC::ClearActivityOverride|API-MMAPI-NPC-ClearActivityOverride]]
- [[MMAPI::NPC::GetCurrentActivity|API-MMAPI-NPC-GetCurrentActivity]]
- [[MMAPI::NPC::GetData|API-MMAPI-NPC-GetData]]
- [[MMAPI::NPC::GetHeartLevel|API-MMAPI-NPC-GetHeartLevel]]
- [[MMAPI::NPC::GetHeartPoints|API-MMAPI-NPC-GetHeartPoints]]
- [[MMAPI::NPC::GetId|API-MMAPI-NPC-GetId]]
- [[MMAPI::NPC::GetInternalName|API-MMAPI-NPC-GetInternalName]]
- [[MMAPI::NPC::GetLikedGifts|API-MMAPI-NPC-GetLikedGifts]]
- [[MMAPI::NPC::GetLocation|API-MMAPI-NPC-GetLocation]]
- [[MMAPI::NPC::GetLovedGifts|API-MMAPI-NPC-GetLovedGifts]]
- [[MMAPI::NPC::HasActivityOverride|API-MMAPI-NPC-HasActivityOverride]]
- [[MMAPI::NPC::IsAtLocation|API-MMAPI-NPC-IsAtLocation]]
- [[MMAPI::NPC::IsGiftable|API-MMAPI-NPC-IsGiftable]]
- [[MMAPI::NPC::KnowsGiftPreference|API-MMAPI-NPC-KnowsGiftPreference]]
- [[MMAPI::NPC::LearnGiftPreference|API-MMAPI-NPC-LearnGiftPreference]]
- [[MMAPI::NPC::LikesGift|API-MMAPI-NPC-LikesGift]]
- [[MMAPI::NPC::LovesGift|API-MMAPI-NPC-LovesGift]]
- [[MMAPI::NPC::ModifyHeartPoints|API-MMAPI-NPC-ModifyHeartPoints]]
- [[MMAPI::NPC::SetActivityOverride|API-MMAPI-NPC-SetActivityOverride]]
- [[MMAPI::NPC::SetHeartPoints|API-MMAPI-NPC-SetHeartPoints]]
- [[MMAPI::NPC::TryFromInternalName|API-MMAPI-NPC-TryFromInternalName]]

