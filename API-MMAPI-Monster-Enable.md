# API: MMAPI::Monster::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Activates Monster utility functions. Cascades to [[MMAPI::Dungeon::Enable|API-MMAPI-Dungeon-Enable]] so [[SpawnMonster|API-MMAPI-Monster-SpawnMonster]] can use the latched DungeonRunner context.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use [[SpawnMonster|API-MMAPI-Monster-SpawnMonster]].

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Monster::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
