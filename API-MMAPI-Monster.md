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

- [[MMAPI::Monster::Enable|API-MMAPI-Monster-Enable]]

### Types And Contexts

- [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]
- [[MMAPI::Monster::SpawnMonsterContext|API-MMAPI-Monster-SpawnMonsterContext]]

### Hooks

- [[MMAPI::Monster::Hooks::AfterDrawMonster|API-MMAPI-Monster-Hooks-AfterDrawMonster]]
- [[MMAPI::Monster::Hooks::BeforeMonsterSpawn|API-MMAPI-Monster-Hooks-BeforeMonsterSpawn]]

### Functions

- [[MMAPI::Monster::ForEachId|API-MMAPI-Monster-ForEachId]]
- [[MMAPI::Monster::SpawnMonster|API-MMAPI-Monster-SpawnMonster]]

