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

- [`MMAPI::StatusEffect::Enable`](API-MMAPI-StatusEffect-Enable.md)

### Types And Contexts

- [`MMAPI::StatusEffect::CancelStatusEffectContext`](API-MMAPI-StatusEffect-CancelStatusEffectContext.md)
- [`MMAPI::StatusEffect::Ids`](API-MMAPI-StatusEffect-Ids.md)
- [`MMAPI::StatusEffect::RegisterStatusEffectContext`](API-MMAPI-StatusEffect-RegisterStatusEffectContext.md)

### Hooks

- [`MMAPI::StatusEffect::Hooks::BeforeCancelStatusEffect`](API-MMAPI-StatusEffect-Hooks-BeforeCancelStatusEffect.md)
- [`MMAPI::StatusEffect::Hooks::BeforeRegisterStatusEffect`](API-MMAPI-StatusEffect-Hooks-BeforeRegisterStatusEffect.md)

### Functions

- [`MMAPI::StatusEffect::Cancel`](API-MMAPI-StatusEffect-Cancel.md)
- [`MMAPI::StatusEffect::ForEachId`](API-MMAPI-StatusEffect-ForEachId.md)
- [`MMAPI::StatusEffect::InfiniteDuration`](API-MMAPI-StatusEffect-InfiniteDuration.md)
- [`MMAPI::StatusEffect::RegisterForDuration`](API-MMAPI-StatusEffect-RegisterForDuration.md)
- [`MMAPI::StatusEffect::RegisterPersistent`](API-MMAPI-StatusEffect-RegisterPersistent.md)

