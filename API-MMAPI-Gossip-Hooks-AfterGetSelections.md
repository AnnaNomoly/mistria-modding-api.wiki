# API: MMAPI::Gossip::Hooks::AfterGetSelections

> [[API Reference|API-Reference]] / [[MMAPI::Gossip|API-MMAPI-Gossip]]

Registers a callback that runs after the game's `get_gossip_selections` script. Read `ctx.GetSelections()` to inspect the selections array, `ctx.Count()` for its size, and call `ctx.Clear()` to suppress gossip for this fire (the game falls through to play the "no_gossip" conversation, which mods can intercept via `Text::Hooks::BeforePlayConversation`).

## Syntax

```cpp
MMAPI::Status AfterGetSelections(
    void(*callback)(MMAPI::Gossip::AfterGetSelectionsContext&)
);
```

## Context

The callback receives [[MMAPI::Gossip::AfterGetSelectionsContext|API-MMAPI-Gossip-AfterGetSelectionsContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSelections()` | Returns the gossip selections array the game produced. |
| `ctx.Count()` | Returns the current number of gossip selections. |
| `ctx.Clear()` | Replaces the selections array with an empty one. |

## Usage

```cpp
MMAPI::Gossip::Hooks::AfterGetSelections(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Gossip::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Gossip::AfterGetSelectionsContext|API-MMAPI-Gossip-AfterGetSelectionsContext]] reference.
