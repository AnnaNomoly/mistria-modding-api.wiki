# API: MMAPI::Dates

Date metadata, eligibility overrides, direct date starting, and date run hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Dates::Enable()` before using overrides, `Start()`, or date hooks. Metadata accessors read game data directly and do not require `Enable()`.

## Pages

### Setup

- [[MMAPI::Dates::Enable|API-MMAPI-Dates-Enable]]

### Types And Contexts

- [[MMAPI::Dates::AfterRunDateContext|API-MMAPI-Dates-AfterRunDateContext]]
- [[MMAPI::Dates::BeforeRunDateContext|API-MMAPI-Dates-BeforeRunDateContext]]
- [[MMAPI::Dates::Ids|API-MMAPI-Dates-Ids]]

### Hooks

- [[MMAPI::Dates::Hooks::AfterRunDate|API-MMAPI-Dates-Hooks-AfterRunDate]]
- [[MMAPI::Dates::Hooks::BeforeRunDate|API-MMAPI-Dates-Hooks-BeforeRunDate]]

### Functions

- [[MMAPI::Dates::ClearAriEligibilityOverride|API-MMAPI-Dates-ClearAriEligibilityOverride]]
- [[MMAPI::Dates::ClearCanGoOnDatesOverride|API-MMAPI-Dates-ClearCanGoOnDatesOverride]]
- [[MMAPI::Dates::ClearNpcEligibilityOverride|API-MMAPI-Dates-ClearNpcEligibilityOverride]]
- [[MMAPI::Dates::ClearOutfitOverride|API-MMAPI-Dates-ClearOutfitOverride]]
- [[MMAPI::Dates::ForEachId|API-MMAPI-Dates-ForEachId]]
- [[MMAPI::Dates::GetCutsceneName|API-MMAPI-Dates-GetCutsceneName]]
- [[MMAPI::Dates::GetDescription|API-MMAPI-Dates-GetDescription]]
- [[MMAPI::Dates::GetName|API-MMAPI-Dates-GetName]]
- [[MMAPI::Dates::GetOutfitForDate|API-MMAPI-Dates-GetOutfitForDate]]
- [[MMAPI::Dates::IsAriEligibleForDate|API-MMAPI-Dates-IsAriEligibleForDate]]
- [[MMAPI::Dates::IsNpcEligibleForDate|API-MMAPI-Dates-IsNpcEligibleForDate]]
- [[MMAPI::Dates::SetAriEligibilityOverride|API-MMAPI-Dates-SetAriEligibilityOverride]]
- [[MMAPI::Dates::SetCanGoOnDatesOverride|API-MMAPI-Dates-SetCanGoOnDatesOverride]]
- [[MMAPI::Dates::SetNpcEligibilityOverride|API-MMAPI-Dates-SetNpcEligibilityOverride]]
- [[MMAPI::Dates::SetOutfitOverride|API-MMAPI-Dates-SetOutfitOverride]]
- [[MMAPI::Dates::Start|API-MMAPI-Dates-Start]]
