# API: MMAPI::Player::SetCardinal

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Sets Ari's cardinal direction.

## Syntax

> Enum: [[MMAPI::Player::Cardinal|API-MMAPI-Player-Cardinal]]

```cpp
void SetCardinal(MMAPI::Player::Cardinal cardinal);
```

## Parameters

#### cardinal

The cardinal direction to set.

## Usage

> Enum: [[MMAPI::Player::Cardinal|API-MMAPI-Player-Cardinal]]

```cpp
MMAPI::Player::SetCardinal(MMAPI::Player::Cardinal::South);
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called and a live `obj_ari` instance to have been observed.

## Notes

This changes the discrete direction field used by the game for attack and movement direction logic. To set the visual angle too, use [[MMAPI::Player::FaceCardinal|API-MMAPI-Player-FaceCardinal]].
