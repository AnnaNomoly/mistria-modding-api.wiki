# API: MMAPI::Fish::Hooks::AfterDiveCelebration

> [[API Reference|API-Reference]] / [[MMAPI::Fish|API-MMAPI-Fish]]

Registers a callback that runs after the game's dive celebration-data script. Fires when the game has computed the rewards for a successful dive, the give_item that follows hands the player the celebration's items. Same shape as AfterFishCelebration; the two are split because most mods care about one or the other.

## Syntax

```cpp
MMAPI::Status AfterDiveCelebration(void(*callback)());
```

## Usage

```cpp
MMAPI::Fish::Hooks::AfterDiveCelebration(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Fish::Enable()`.

## Notes

This hook does not use a context struct. The callback is parameterless: `void OnCallback()`.
