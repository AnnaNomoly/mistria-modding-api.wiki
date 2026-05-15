# API: MMAPI::Player::IsInState

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Returns true if Ari is currently in the given player state.

## Syntax

> Enum: [[MMAPI::Player::States|API-MMAPI-Player-States]]

```cpp
bool IsInState(MMAPI::Player::States state);
```

## Parameters

`state`
: The player state to check.

## Usage

> Enum: [[MMAPI::Player::States|API-MMAPI-Player-States]]

```cpp
if (MMAPI::Player::IsInState(MMAPI::Player::States::HoldToUse))
{
    YYTK::RValue held_item_id = MMAPI::Player::GetHeldItemId();
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

`true` if Ari is currently in the requested state; otherwise `false`. If the required context is unavailable, returns `false`.
