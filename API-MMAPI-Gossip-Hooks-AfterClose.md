# API: MMAPI::Gossip::Hooks::AfterClose

> [[API Reference|API-Reference]] / [[MMAPI::Gossip|API-MMAPI-Gossip]]

Registers a callback that runs after the game's `on_close@GossipMenu@GossipMenu` script, fires whenever the gossip menu closes. Use to react after dismissal (e.g. to grant a "gossip again" perk by resetting `has_gossiped_today`).

## Syntax

```cpp
MMAPI::Status AfterClose(void(*callback)());
```

## Usage

```cpp
MMAPI::Gossip::Hooks::AfterClose(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Gossip::Enable()`.

## Notes

This hook does not use a context struct. The callback is parameterless: `void OnCallback()`.
