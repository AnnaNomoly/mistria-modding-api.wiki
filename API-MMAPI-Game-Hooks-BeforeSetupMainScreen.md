# API: MMAPI::Game::Hooks::BeforeSetupMainScreen

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs before the title menu's `setup_main_screen` script.

## Syntax

```cpp
MMAPI::Status BeforeSetupMainScreen(void(*callback)());
```

## Parameters

`callback`
: A function called before the title menu setup script runs.

## Usage

`setup_main_screen` runs both at game launch and every time the player exits a save back to the title screen. Use this hook to reset per-save mod state.

```cpp
void HandleSetupMainScreen()
{
    // Reset any state tied to the previous save.
}

MMAPI::Game::Hooks::BeforeSetupMainScreen(HandleSetupMainScreen);
```

> [!TIP]
> MMAPI automatically clears its instance reference map and fires every module's "return-to-title" handler before this callback runs. You do not need to reset MMAPI's captured state manually.

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
