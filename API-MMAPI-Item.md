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

- [`MMAPI::Item::Enable`](API-MMAPI-Item-Enable.md)

### Types And Contexts

- [`MMAPI::Item::CreateItemPrototypesContext`](API-MMAPI-Item-CreateItemPrototypesContext.md)
- [`MMAPI::Item::DropItemContext`](API-MMAPI-Item-DropItemContext.md)
- [`MMAPI::Item::GetDisplayDescriptionContext`](API-MMAPI-Item-GetDisplayDescriptionContext.md)
- [`MMAPI::Item::GetDisplayNameContext`](API-MMAPI-Item-GetDisplayNameContext.md)
- [`MMAPI::Item::GetTreasureContext`](API-MMAPI-Item-GetTreasureContext.md)
- [`MMAPI::Item::GetUiIconContext`](API-MMAPI-Item-GetUiIconContext.md)
- [`MMAPI::Item::GiveItemContext`](API-MMAPI-Item-GiveItemContext.md)
- [`MMAPI::Item::UseItemContext`](API-MMAPI-Item-UseItemContext.md)

### Hooks

- [`MMAPI::Item::Hooks::AfterCreateItemPrototypes`](API-MMAPI-Item-Hooks-AfterCreateItemPrototypes.md)
- [`MMAPI::Item::Hooks::AfterGetDisplayDescription`](API-MMAPI-Item-Hooks-AfterGetDisplayDescription.md)
- [`MMAPI::Item::Hooks::AfterGetDisplayName`](API-MMAPI-Item-Hooks-AfterGetDisplayName.md)
- [`MMAPI::Item::Hooks::AfterGetUiIcon`](API-MMAPI-Item-Hooks-AfterGetUiIcon.md)
- [`MMAPI::Item::Hooks::BeforeDropItem`](API-MMAPI-Item-Hooks-BeforeDropItem.md)
- [`MMAPI::Item::Hooks::BeforeGetTreasure`](API-MMAPI-Item-Hooks-BeforeGetTreasure.md)
- [`MMAPI::Item::Hooks::BeforeGiveItem`](API-MMAPI-Item-Hooks-BeforeGiveItem.md)
- [`MMAPI::Item::Hooks::BeforeUseItem`](API-MMAPI-Item-Hooks-BeforeUseItem.md)

### Functions

- [`MMAPI::Item::Drop`](API-MMAPI-Item-Drop.md)
- [`MMAPI::Item::GetBinValue`](API-MMAPI-Item-GetBinValue.md)
- [`MMAPI::Item::GetDamage`](API-MMAPI-Item-GetDamage.md)
- [`MMAPI::Item::GetIdFromInternalName`](API-MMAPI-Item-GetIdFromInternalName.md)
- [`MMAPI::Item::GetIdsWithTag`](API-MMAPI-Item-GetIdsWithTag.md)
- [`MMAPI::Item::GetInternalName`](API-MMAPI-Item-GetInternalName.md)
- [`MMAPI::Item::GetLocalizationKey`](API-MMAPI-Item-GetLocalizationKey.md)
- [`MMAPI::Item::GetLocalizedName`](API-MMAPI-Item-GetLocalizedName.md)
- [`MMAPI::Item::GetMaxStack`](API-MMAPI-Item-GetMaxStack.md)
- [`MMAPI::Item::GetRenownValue`](API-MMAPI-Item-GetRenownValue.md)
- [`MMAPI::Item::GetStaminaModifier`](API-MMAPI-Item-GetStaminaModifier.md)
- [`MMAPI::Item::GetStoreValue`](API-MMAPI-Item-GetStoreValue.md)
- [`MMAPI::Item::HasBeenAcquired`](API-MMAPI-Item-HasBeenAcquired.md)
- [`MMAPI::Item::HasBeenDonated`](API-MMAPI-Item-HasBeenDonated.md)
- [`MMAPI::Item::HasTag`](API-MMAPI-Item-HasTag.md)
- [`MMAPI::Item::SetBinValue`](API-MMAPI-Item-SetBinValue.md)
- [`MMAPI::Item::SetDamage`](API-MMAPI-Item-SetDamage.md)
- [`MMAPI::Item::SetStaminaModifier`](API-MMAPI-Item-SetStaminaModifier.md)
- [`MMAPI::Item::SetStoreValue`](API-MMAPI-Item-SetStoreValue.md)

