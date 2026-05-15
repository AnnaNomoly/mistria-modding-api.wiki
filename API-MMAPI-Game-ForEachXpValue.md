# API: MMAPI::Game::ForEachXpValue

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Invokes a callable with every `MMAPI::Game::XpValues` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachXpValue(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Game::XpValues` argument.

## Usage

```cpp
MMAPI::Game::ForEachXpValue([](MMAPI::Game::XpValues key)
{
    YYTK::RValue xp = MMAPI::Game::GetXpValue(key);
    // ...
});
```

## Notes

`MMAPI::Game::XpValueCount` is the total number of `XpValues` values and can be used directly when manual iteration is preferred.
