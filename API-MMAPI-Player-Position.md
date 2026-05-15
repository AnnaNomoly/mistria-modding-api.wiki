# API: MMAPI::Player::Position

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Stores Ari's room position.

## Syntax

```cpp
struct Position
{
    double x = 0.0;
    double y = 0.0;
};
```

## Members

#### x

The X room coordinate.

#### y

The Y room coordinate.

## Usage

```cpp
auto position = MMAPI::Player::GetPosition();
if (position)
{
    MMAPI::Log::Info("Ari is at %.2f, %.2f", position->x, position->y);
}
```
