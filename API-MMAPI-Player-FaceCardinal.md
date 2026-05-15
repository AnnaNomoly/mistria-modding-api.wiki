# API: MMAPI::Player::FaceCardinal

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Sets both Ari's cardinal direction and visual facing direction.

## Syntax

> Enum: [[MMAPI::Player::Cardinal|API-MMAPI-Player-Cardinal]]

```cpp
void FaceCardinal(MMAPI::Player::Cardinal cardinal);
```

## Parameters

#### cardinal

The cardinal direction Ari should face.

## Usage

> Enum: [[MMAPI::Player::Cardinal|API-MMAPI-Player-Cardinal]]

```cpp
MMAPI::Player::FaceCardinal(MMAPI::Player::Cardinal::North);
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called and a live `obj_ari` instance to have been observed.

## Notes

This is equivalent to calling `SetCardinal(cardinal)` and `FaceDir(CardinalToDegrees(cardinal))`.
