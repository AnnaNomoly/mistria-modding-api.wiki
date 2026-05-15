# API: MMAPI::Game::StopSceneAudio

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Stops the currently playing SceneAudioPlayer track.

## Syntax

```cpp
bool StopSceneAudio();
```

## Usage

Use this when you need the game to choose a new scene audio track on the next play call.

```cpp
if (MMAPI::Game::StopSceneAudio())
{
    // The stop script was invoked.
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Game::Enable|API-MMAPI-Game-Enable]] to have been called and a scene audio play to have been observed this session.

## Return Value

Returns `true` if the stop script was invoked; otherwise returns `false`.
