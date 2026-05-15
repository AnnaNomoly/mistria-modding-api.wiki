# API: MMAPI::Player::ForEachTool

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Invokes a callback for every `Tool` value.

## Syntax

```cpp
template <typename Fn>
void ForEachTool(Fn fn);
```

## Parameters

#### fn

A callable invoked as `fn(tool)` for each `Tool` value.

## Usage

> Enum: [[MMAPI::Player::Tool|API-MMAPI-Player-Tool]]

```cpp
MMAPI::Player::ForEachTool([](MMAPI::Player::Tool tool)
{
    MMAPI::Log::Info("Tool ID: %d", static_cast<int>(tool));
});
```
