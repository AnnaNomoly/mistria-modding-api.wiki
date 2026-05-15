# API: MMAPI::Player::Hooks::AfterHeldItem

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs after the game's `held_item@Ari@Ari` script, fired whenever the game queries Ari's currently held item. Push-style counterpart to the pull-style `MMAPI::Player::GetHeldItem`; useful for caching the held item id at firing time.

## Syntax

```cpp
MMAPI::Status AfterHeldItem(
    void(*callback)(MMAPI::Player::HeldItemContext&)
);
```

## Context

The callback receives [[MMAPI::Player::HeldItemContext|API-MMAPI-Player-HeldItemContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetItemId()` | Returns Ari's held item ID, or `-1` if no held item could be resolved. |

## Parameters

`callback`
: A function called with a [[MMAPI::Player::HeldItemContext|API-MMAPI-Player-HeldItemContext]]. Use `ctx.GetItemId()` to read the held item's item_id (or `-1` if the game's `held_item` script returned an undefined Result or the Result struct lacked an `item_id` member).

## Usage

```cpp
static int cached_held_item_id = -1;

void HandleHeldItem(MMAPI::Player::HeldItemContext& ctx)
{
    cached_held_item_id = ctx.GetItemId();
}

MMAPI::Player::Hooks::AfterHeldItem(HandleHeldItem);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
