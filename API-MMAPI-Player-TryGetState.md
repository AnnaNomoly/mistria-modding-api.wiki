# API: MMAPI::Player::TryGetState

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Gets Ari's current player state.

## Syntax

> Enum: [[MMAPI::Player::States|API-MMAPI-Player-States]]

```cpp
bool TryGetState(MMAPI::Player::States& state);
```

## Parameters

`state`
: Receives Ari's current player state when the function returns `true`.

## Usage

> Enum: [[MMAPI::Player::States|API-MMAPI-Player-States]]

```cpp
MMAPI::Player::States state;
if (MMAPI::Player::TryGetState(state) &&
    state == MMAPI::Player::States::HoldToUse)
{
    YYTK::RValue held_item_id = MMAPI::Player::GetHeldItemId();
}
```

## Return Value

`true` if Ari's current player state was resolved; otherwise `false`.

> [!IMPORTANT]
> Requires `MMAPI::Player::Enable()` to have been called.
