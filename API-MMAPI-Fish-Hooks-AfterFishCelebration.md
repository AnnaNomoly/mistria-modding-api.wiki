# API: MMAPI::Fish::Hooks::AfterFishCelebration

> [[API Reference|API-Reference]] / [[MMAPI::Fish|API-MMAPI-Fish]]

Registers a callback that runs after the game's fish celebration-data script. Fires when the game has computed the rewards for a successful fishing catch, the give_item that follows hands the player the celebration's items, so this is the right signal for "react to fishing success" patterns (e.g. flagging the next give_item for duplication).

## Syntax

```cpp
MMAPI::Status AfterFishCelebration(void(*callback)());
```

## Usage

```cpp
MMAPI::Fish::Hooks::AfterFishCelebration(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Fish::Enable()`.

## Notes

This hook does not use a context struct. The callback is parameterless: `void OnCallback()`.
