# API: MMAPI::Player::ForEachState

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Invokes a callable with every `MMAPI::Player::States` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachState(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Player::States` argument.

## Usage

> Enum: [[MMAPI::Player::States|API-MMAPI-Player-States]]

```cpp
MMAPI::Player::ForEachState([](MMAPI::Player::States state)
{
    // ...
});
```

## Notes

`MMAPI::Player::StateCount` is the total number of `States` values and can be used directly when manual iteration is preferred.
