# API: MMAPI::Player::FaceDir

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Sets Ari's visual facing direction.

## Syntax

```cpp
void FaceDir(double degrees);
```

## Parameters

#### degrees

The direction Ari should face, in GameMaker degrees.

## Usage

```cpp
MMAPI::Player::FaceDir(90.0);
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called and a live `obj_ari` instance to have been observed.
