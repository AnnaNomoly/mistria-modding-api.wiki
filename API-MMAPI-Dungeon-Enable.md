# API: MMAPI::Dungeon::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Activates Dungeon utility functions that directly call game scripts. Installs the `on_room_start` hook so MMAPI can resolve the live DungeonRunner for dungeon helpers, and tracks the game's dungeon-room check for [[IsDungeonRoom|API-MMAPI-Dungeon-IsDungeonRoom]]. Cached Dungeon state is cleared when the game returns to the title screen.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use [[EnterDungeon|API-MMAPI-Dungeon-EnterDungeon]], [[IsDungeonRoom|API-MMAPI-Dungeon-IsDungeonRoom]], and [[Hooks::AfterDungeonRoomStart|API-MMAPI-Dungeon-Hooks-AfterDungeonRoomStart]]. Cascades to [[MMAPI::Instance::Enable|API-MMAPI-Instance-Enable]].

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Dungeon::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.
