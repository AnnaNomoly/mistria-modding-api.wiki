# API: MMAPI::Player::SetPosition

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Sets Ari's current room position.

## Syntax

```cpp
void SetPosition(double x, double y);
```

## Parameters

#### x

The new X room coordinate.

#### y

The new Y room coordinate.

## Usage

```cpp
MMAPI::Player::SetPosition(320.0, 180.0);
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.
