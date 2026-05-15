# API: MMAPI::Monster

Contains monster identifiers, spawn helpers, and monster hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Monster::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Monster::Enable`](API-MMAPI-Monster-Enable.md)

### Types And Contexts

- [`MMAPI::Monster::Ids`](API-MMAPI-Monster-Ids.md)
- [`MMAPI::Monster::SpawnMonsterContext`](API-MMAPI-Monster-SpawnMonsterContext.md)

### Hooks

- [`MMAPI::Monster::Hooks::AfterDrawMonster`](API-MMAPI-Monster-Hooks-AfterDrawMonster.md)
- [`MMAPI::Monster::Hooks::BeforeMonsterSpawn`](API-MMAPI-Monster-Hooks-BeforeMonsterSpawn.md)

### Functions

- [`MMAPI::Monster::ForEachId`](API-MMAPI-Monster-ForEachId.md)
- [`MMAPI::Monster::SpawnMonster`](API-MMAPI-Monster-SpawnMonster.md)

