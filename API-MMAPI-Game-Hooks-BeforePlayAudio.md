# API: MMAPI::Game::Hooks::BeforePlayAudio

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs before the game's scene audio player plays a clip.

## Syntax

```cpp
MMAPI::Status BeforePlayAudio(
    void(*callback)(MMAPI::Game::PlayAudioContext&)
);
```

## Context

The callback receives [[MMAPI::Game::PlayAudioContext|API-MMAPI-Game-PlayAudioContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAudioName()` | Returns the audio asset name the scene audio player is about to play. |
| `ctx.SetAudioName(name)` | Replaces the audio asset name before playback. |
| `ctx.Cancel()` | Prevents this audio play call from reaching the game. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Game::PlayAudioContext|API-MMAPI-Game-PlayAudioContext]]. Use `ctx.SetAudioName()` to swap the audio clip, or `ctx.Cancel()` to suppress playback.

## Usage

```cpp
void HandlePlayAudio(MMAPI::Game::PlayAudioContext& ctx)
{
    if (ctx.GetAudioName() == "snd_some_annoying_sound")
        ctx.Cancel();
}

MMAPI::Game::Hooks::BeforePlayAudio(HandlePlayAudio);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
