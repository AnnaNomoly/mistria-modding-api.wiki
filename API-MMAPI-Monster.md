# API: MMAPI::Monster

Contains monster identifiers, spawn helpers, live monster instance helpers, and monster hooks.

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

- [[MMAPI::Monster::Categories|API-MMAPI-Monster-Categories]]
- [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]
- [[MMAPI::Monster::SpawnMonsterContext|API-MMAPI-Monster-SpawnMonsterContext]]
- [[MMAPI::Monster::States::Barrel|API-MMAPI-Monster-States-Barrel]]
- [[MMAPI::Monster::States::Bat|API-MMAPI-Monster-States-Bat]]
- [[MMAPI::Monster::States::Cat|API-MMAPI-Monster-States-Cat]]
- [[MMAPI::Monster::States::Clod|API-MMAPI-Monster-States-Clod]]
- [[MMAPI::Monster::States::Enchantern|API-MMAPI-Monster-States-Enchantern]]
- [[MMAPI::Monster::States::Mimic|API-MMAPI-Monster-States-Mimic]]
- [[MMAPI::Monster::States::Mite|API-MMAPI-Monster-States-Mite]]
- [[MMAPI::Monster::States::RockStack|API-MMAPI-Monster-States-RockStack]]
- [[MMAPI::Monster::States::Sap|API-MMAPI-Monster-States-Sap]]
- [[MMAPI::Monster::States::Shroom|API-MMAPI-Monster-States-Shroom]]
- [[MMAPI::Monster::States::Spirit|API-MMAPI-Monster-States-Spirit]]
- [[MMAPI::Monster::States::Statue|API-MMAPI-Monster-States-Statue]]
- [[MMAPI::Monster::States::Tome|API-MMAPI-Monster-States-Tome]]

### Hooks

- [[MMAPI::Monster::Hooks::AfterDrawMonster|API-MMAPI-Monster-Hooks-AfterDrawMonster]]
- [[MMAPI::Monster::Hooks::BeforeMonsterSpawn|API-MMAPI-Monster-Hooks-BeforeMonsterSpawn]]

### Functions

- [[MMAPI::Monster::ForEachId|API-MMAPI-Monster-ForEachId]]
- [[MMAPI::Monster::GetInternalName|API-MMAPI-Monster-GetInternalName]]
- [[MMAPI::Monster::GetStateId|API-MMAPI-Monster-GetStateId]]
- [[MMAPI::Monster::HasConfig|API-MMAPI-Monster-HasConfig]]
- [[MMAPI::Monster::HasHitPoints|API-MMAPI-Monster-HasHitPoints]]
- [[MMAPI::Monster::HasMonsterId|API-MMAPI-Monster-HasMonsterId]]
- [[MMAPI::Monster::IsInState|API-MMAPI-Monster-IsInState]]
- [[MMAPI::Monster::SetDamage|API-MMAPI-Monster-SetDamage]]
- [[MMAPI::Monster::SetHitPoints|API-MMAPI-Monster-SetHitPoints]]
- [[MMAPI::Monster::SpawnMonster|API-MMAPI-Monster-SpawnMonster]]
- [[MMAPI::Monster::TryGetDamage|API-MMAPI-Monster-TryGetDamage]]
- [[MMAPI::Monster::TryGetHitPoints|API-MMAPI-Monster-TryGetHitPoints]]
- [[MMAPI::Monster::TryGetMonsterId|API-MMAPI-Monster-TryGetMonsterId]]
- [[MMAPI::Monster::TryFromInternalName|API-MMAPI-Monster-TryFromInternalName]]
- [[MMAPI::Monster::TryMarkProcessed|API-MMAPI-Monster-TryMarkProcessed]]
