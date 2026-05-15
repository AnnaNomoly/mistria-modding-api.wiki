# API: MMAPI::Damage

Contains hooks for damage packets and damage results.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Damage::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Damage::Enable`](API-MMAPI-Damage-Enable.md)

### Types And Contexts

- [`MMAPI::Damage::AfterDamageContext`](API-MMAPI-Damage-AfterDamageContext.md)
- [`MMAPI::Damage::BeforeDamageContext`](API-MMAPI-Damage-BeforeDamageContext.md)

### Hooks

- [`MMAPI::Damage::Hooks::AfterDamage`](API-MMAPI-Damage-Hooks-AfterDamage.md)
- [`MMAPI::Damage::Hooks::BeforeDamage`](API-MMAPI-Damage-Hooks-BeforeDamage.md)

