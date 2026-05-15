# API: MMAPI::StatusEffect

Contains status effect identifiers, registration/cancel helpers, and status effect hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::StatusEffect::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [[MMAPI::StatusEffect::Enable|API-MMAPI-StatusEffect-Enable]]

### Types And Contexts

- [[MMAPI::StatusEffect::CancelStatusEffectContext|API-MMAPI-StatusEffect-CancelStatusEffectContext]]
- [[MMAPI::StatusEffect::Ids|API-MMAPI-StatusEffect-Ids]]
- [[MMAPI::StatusEffect::RegisterStatusEffectContext|API-MMAPI-StatusEffect-RegisterStatusEffectContext]]

### Hooks

- [[MMAPI::StatusEffect::Hooks::BeforeCancelStatusEffect|API-MMAPI-StatusEffect-Hooks-BeforeCancelStatusEffect]]
- [[MMAPI::StatusEffect::Hooks::BeforeRegisterStatusEffect|API-MMAPI-StatusEffect-Hooks-BeforeRegisterStatusEffect]]

### Functions

- [[MMAPI::StatusEffect::Cancel|API-MMAPI-StatusEffect-Cancel]]
- [[MMAPI::StatusEffect::CancelAll|API-MMAPI-StatusEffect-CancelAll]]
- [[MMAPI::StatusEffect::ForEachId|API-MMAPI-StatusEffect-ForEachId]]
- [[MMAPI::StatusEffect::GetActive|API-MMAPI-StatusEffect-GetActive]]
- [[MMAPI::StatusEffect::InfiniteDuration|API-MMAPI-StatusEffect-InfiniteDuration]]
- [[MMAPI::StatusEffect::IsActive|API-MMAPI-StatusEffect-IsActive]]
- [[MMAPI::StatusEffect::RegisterForDuration|API-MMAPI-StatusEffect-RegisterForDuration]]
- [[MMAPI::StatusEffect::RegisterPersistent|API-MMAPI-StatusEffect-RegisterPersistent]]

