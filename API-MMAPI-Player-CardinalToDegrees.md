# API: MMAPI::Player::CardinalToDegrees

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Converts a cardinal direction to a GameMaker direction angle.

## Syntax

> Enum: [[MMAPI::Player::Cardinal|API-MMAPI-Player-Cardinal]]

```cpp
constexpr double CardinalToDegrees(MMAPI::Player::Cardinal cardinal);
```

## Parameters

#### cardinal

The cardinal direction to convert.

## Usage

> Enum: [[MMAPI::Player::Cardinal|API-MMAPI-Player-Cardinal]]

```cpp
double degrees = MMAPI::Player::CardinalToDegrees(MMAPI::Player::Cardinal::West);
MMAPI::Player::FaceDir(degrees);
```

## Return Value

`0.0` for east, `90.0` for north, `180.0` for west, and `270.0` for south.
