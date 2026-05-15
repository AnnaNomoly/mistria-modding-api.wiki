# API: MMAPI::Game::Hooks::BeforeSaveGame

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs before the game's `save_game` script.

## Syntax

```cpp
MMAPI::Status BeforeSaveGame(
    void(*callback)(MMAPI::Game::SaveGameContext&)
);
```

## Context

The callback receives [[MMAPI::Game::SaveGameContext|API-MMAPI-Game-SaveGameContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSavePath()` | Returns the absolute path the game is about to save to, or an empty string view if unavailable. |
| `ctx.GetSavePrefix()` | Returns the stable per-save identifier extracted from the save filename. |
| `ctx.Cancel()` | Prevents the current `save_game` call from running. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Game::SaveGameContext|API-MMAPI-Game-SaveGameContext]]. Use `ctx.Cancel()` to prevent the save from happening.

## Usage

```cpp
void HandleSaveGame(MMAPI::Game::SaveGameContext& ctx)
{
    if (mod_should_block_saves)
        ctx.Cancel();
}

MMAPI::Game::Hooks::BeforeSaveGame(HandleSaveGame);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
