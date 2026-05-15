# API: MMAPI::Bug

Contains helpers and hooks for spawning bugs.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Bug::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Bug::Enable`](API-MMAPI-Bug-Enable.md)

### Types And Contexts

- [`MMAPI::Bug::BugSpawnContext`](API-MMAPI-Bug-BugSpawnContext.md)

### Hooks

- [`MMAPI::Bug::Hooks::AfterBugSpawn`](API-MMAPI-Bug-Hooks-AfterBugSpawn.md)

### Functions

- [`MMAPI::Bug::Spawn`](API-MMAPI-Bug-Spawn.md)
- [`MMAPI::Bug::SpawnCustom`](API-MMAPI-Bug-SpawnCustom.md)

