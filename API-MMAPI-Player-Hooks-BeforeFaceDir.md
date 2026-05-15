# API: MMAPI::Player::Hooks::BeforeFaceDir

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Registers a callback that runs before the game's `face_dir@obj_ari` script, fired whenever the game updates Ari's facing direction. The callback observes the direction the game is about to apply (raw GameMaker degrees).

## Syntax

```cpp
MMAPI::Status BeforeFaceDir(
    void(*callback)(MMAPI::Player::FaceDirContext&)
);
```

## Context

The callback receives [[MMAPI::Player::FaceDirContext|API-MMAPI-Player-FaceDirContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetDirectionDegrees()` | Returns the direction the game is about to apply, in GameMaker degrees. |

## Parameters

`callback`
: A function called with a [[MMAPI::Player::FaceDirContext|API-MMAPI-Player-FaceDirContext]]. Use `ctx.GetDirectionDegrees()` to read the direction the game is about to apply, in GameMaker degrees (0 = right, 90 = up, 180 = left, 270 = down).

## Usage

```cpp
static double last_facing_degrees = 0.0;

void HandleFaceDir(MMAPI::Player::FaceDirContext& ctx)
{
    last_facing_degrees = ctx.GetDirectionDegrees();
}

MMAPI::Player::Hooks::BeforeFaceDir(HandleFaceDir);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
