# API: MMAPI::Bug::Hooks::AfterBugSpawn

> [[API Reference|API-Reference]] / [[MMAPI::Bug|API-MMAPI-Bug]]

Registers a callback that runs after a bug's setup script finishes, i.e. the moment a bug has just spawned and been initialized.

## Syntax

```cpp
MMAPI::Status AfterBugSpawn(
    void(*callback)(MMAPI::Bug::BugSpawnContext&)
);
```

## Context

The callback receives [[MMAPI::Bug::BugSpawnContext|API-MMAPI-Bug-BugSpawnContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetBug()` | Returns the live bug instance whose setup script just finished. |
| `ctx.GetItemId()` | Returns the spawned bug's item ID, or `-1` if unavailable. |

## Parameters

`callback`
: A function called with a [[MMAPI::Bug::BugSpawnContext|API-MMAPI-Bug-BugSpawnContext]] containing the live bug instance and its item ID. The bug instance is fully initialized. Your callback can read or modify its properties (position, etc.) before the next tick.

## Usage

```cpp
void HandleBugSpawn(MMAPI::Bug::BugSpawnContext& ctx)
{
    YYTK::CInstance* bug = ctx.GetBug();
    int item_id = ctx.GetItemId();

    // Example: relocate the bug to a custom position right after spawn.
    YYTK::RValue new_x = 320;
    YYTK::RValue new_y = 240;
    g_ModuleInterface->SetBuiltin("x", bug, NULL_INDEX, new_x);
    g_ModuleInterface->SetBuiltin("y", bug, NULL_INDEX, new_y);
}

MMAPI::Bug::Hooks::AfterBugSpawn(HandleBugSpawn);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
