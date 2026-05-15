# API: MMAPI::Item

Contains item data helpers, item prototype access, item hooks, and item drop helpers.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Item::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [[MMAPI::Item::Enable|API-MMAPI-Item-Enable]]

### Types And Contexts

- [[MMAPI::Item::CreateItemPrototypesContext|API-MMAPI-Item-CreateItemPrototypesContext]]
- [[MMAPI::Item::DropItemContext|API-MMAPI-Item-DropItemContext]]
- [[MMAPI::Item::GetDisplayDescriptionContext|API-MMAPI-Item-GetDisplayDescriptionContext]]
- [[MMAPI::Item::GetDisplayNameContext|API-MMAPI-Item-GetDisplayNameContext]]
- [[MMAPI::Item::GetTreasureContext|API-MMAPI-Item-GetTreasureContext]]
- [[MMAPI::Item::GetUiIconContext|API-MMAPI-Item-GetUiIconContext]]
- [[MMAPI::Item::GiveItemContext|API-MMAPI-Item-GiveItemContext]]
- [[MMAPI::Item::UseItemContext|API-MMAPI-Item-UseItemContext]]

### Hooks

- [[MMAPI::Item::Hooks::AfterCreateItemPrototypes|API-MMAPI-Item-Hooks-AfterCreateItemPrototypes]]
- [[MMAPI::Item::Hooks::AfterGetDisplayDescription|API-MMAPI-Item-Hooks-AfterGetDisplayDescription]]
- [[MMAPI::Item::Hooks::AfterGetDisplayName|API-MMAPI-Item-Hooks-AfterGetDisplayName]]
- [[MMAPI::Item::Hooks::AfterGetUiIcon|API-MMAPI-Item-Hooks-AfterGetUiIcon]]
- [[MMAPI::Item::Hooks::BeforeDropItem|API-MMAPI-Item-Hooks-BeforeDropItem]]
- [[MMAPI::Item::Hooks::BeforeGetTreasure|API-MMAPI-Item-Hooks-BeforeGetTreasure]]
- [[MMAPI::Item::Hooks::BeforeGiveItem|API-MMAPI-Item-Hooks-BeforeGiveItem]]
- [[MMAPI::Item::Hooks::BeforeUseItem|API-MMAPI-Item-Hooks-BeforeUseItem]]

### Functions

- [[MMAPI::Item::Drop|API-MMAPI-Item-Drop]]
- [[MMAPI::Item::FindIdsByName|API-MMAPI-Item-FindIdsByName]]
- [[MMAPI::Item::ForEachItem|API-MMAPI-Item-ForEachItem]]
- [[MMAPI::Item::GetBinValue|API-MMAPI-Item-GetBinValue]]
- [[MMAPI::Item::GetDamage|API-MMAPI-Item-GetDamage]]
- [[MMAPI::Item::GetHealthModifier|API-MMAPI-Item-GetHealthModifier]]
- [[MMAPI::Item::GetIdFromInternalName|API-MMAPI-Item-GetIdFromInternalName]]
- [[MMAPI::Item::GetIdsWithTag|API-MMAPI-Item-GetIdsWithTag]]
- [[MMAPI::Item::GetInternalName|API-MMAPI-Item-GetInternalName]]
- [[MMAPI::Item::GetItemData|API-MMAPI-Item-GetItemData]]
- [[MMAPI::Item::GetLocalizationKey|API-MMAPI-Item-GetLocalizationKey]]
- [[MMAPI::Item::GetLocalizedName|API-MMAPI-Item-GetLocalizedName]]
- [[MMAPI::Item::GetManaModifier|API-MMAPI-Item-GetManaModifier]]
- [[MMAPI::Item::GetMaxStack|API-MMAPI-Item-GetMaxStack]]
- [[MMAPI::Item::GetRenownValue|API-MMAPI-Item-GetRenownValue]]
- [[MMAPI::Item::GetStaminaModifier|API-MMAPI-Item-GetStaminaModifier]]
- [[MMAPI::Item::GetStoreValue|API-MMAPI-Item-GetStoreValue]]
- [[MMAPI::Item::HasBeenAcquired|API-MMAPI-Item-HasBeenAcquired]]
- [[MMAPI::Item::HasBeenDonated|API-MMAPI-Item-HasBeenDonated]]
- [[MMAPI::Item::HasTag|API-MMAPI-Item-HasTag]]
- [[MMAPI::Item::IsDonatable|API-MMAPI-Item-IsDonatable]]
- [[MMAPI::Item::SetBinValue|API-MMAPI-Item-SetBinValue]]
- [[MMAPI::Item::SetDamage|API-MMAPI-Item-SetDamage]]
- [[MMAPI::Item::SetHealthModifier|API-MMAPI-Item-SetHealthModifier]]
- [[MMAPI::Item::SetManaModifier|API-MMAPI-Item-SetManaModifier]]
- [[MMAPI::Item::SetStaminaModifier|API-MMAPI-Item-SetStaminaModifier]]
- [[MMAPI::Item::SetStoreValue|API-MMAPI-Item-SetStoreValue]]

