# API: MMAPI::Engine::StopSoundEffect

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Stops a currently playing game sound effect by asset name.

## Syntax

```cpp
void StopSoundEffect(
    const char* sound_name
);
```

## Parameters

#### sound_name

The GML asset name of the sound, such as `snd_Bell_Bring_Inside`.

## Usage

```cpp
MMAPI::Engine::StopSoundEffect("snd_Bell_Bring_Inside");
```

## Return Value

This function does not return a value.
