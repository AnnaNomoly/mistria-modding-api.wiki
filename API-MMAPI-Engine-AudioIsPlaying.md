# API: MMAPI::Engine::AudioIsPlaying

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Returns true if the given sound effect asset index is currently playing.

## Syntax

```cpp
bool AudioIsPlaying(YYTK::RValue sound_effect_index);
```

## Parameters

#### sound_effect_index

The sound effect asset index to check.

## Usage

```cpp
YYTK::RValue sound_index = MMAPI::Engine::AssetGetIndex("snd_UITrashItem");
if (MMAPI::Engine::AudioIsPlaying(sound_index))
{
    // The sound is currently playing.
}
```

## Return Value

Returns `true` if the sound effect is currently playing; otherwise returns `false`.
