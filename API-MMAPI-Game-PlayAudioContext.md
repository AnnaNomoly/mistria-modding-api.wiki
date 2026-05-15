# API: MMAPI::Game::PlayAudioContext

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Context passed to [[MMAPI::Game::Hooks::BeforePlayAudio|API-MMAPI-Game-Hooks-BeforePlayAudio]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetAudioName() const` | Returns the audio asset name the scene audio player is about to play. |
| `void SetAudioName(std::string name)` | Replaces the audio asset name before the game plays it. |
| `void Cancel()` | Prevents this scene audio play call from reaching the game. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
