# API: MMAPI::Player::GetPosition

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Gets Ari's current room position.

## Syntax

```cpp
std::optional<MMAPI::Player::Position> GetPosition();
```

## Usage

```cpp
auto position = MMAPI::Player::GetPosition();
if (position)
{
    MMAPI::Log::Info("Ari is at %.2f, %.2f", position->x, position->y);
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

Ari's current position, or `std::nullopt` if the required live instance context is unavailable.
