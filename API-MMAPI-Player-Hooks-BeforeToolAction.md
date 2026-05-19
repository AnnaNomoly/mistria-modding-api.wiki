# API: MMAPI::Player::Hooks::BeforeToolAction

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs before each AriFsm tool-action closure. Fires for every `Tool` (Hoe, Axe, PickAxe, Shovel, Net, WateringCan, Sow), branch on `ctx.GetTool()` to route per-tool logic. Use this for pre-action state setup; pair with `AfterToolAction` for post-action observation (e.g. detecting whether stamina was consumed during the action).

## Syntax

```cpp
MMAPI::Status BeforeToolAction(
    void(*callback)(MMAPI::Player::ToolActionContext&)
);
```

## Context

The callback receives [[MMAPI::Player::ToolActionContext|API-MMAPI-Player-ToolActionContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetTool()` | Returns the `MMAPI::Player::Tool` whose AriFsm action is about to run. |

## Usage

```cpp
MMAPI::Player::Hooks::BeforeToolAction(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Player::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Player::ToolActionContext|API-MMAPI-Player-ToolActionContext]] reference.
