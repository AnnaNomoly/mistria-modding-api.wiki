# API: MMAPI::Engine::PlaySoundEffect

> [[API Reference|API-Reference]] / [[MMAPI::Engine|API-MMAPI-Engine]]

Plays a game sound effect by asset name.

## Syntax

    void PlaySoundEffect(
        const char* sound_name,
        int         priority,
        double      gain
    );

## Parameters

#### sound_name

The GML asset name of the sound, such as `snd_sword_swing`.

#### priority

Playback priority. Higher values take precedence when the audio channel limit is reached.

#### gain

Volume multiplier. `0.0` is silent and `1.0` is full volume.

## Return Value

This function does not return a value.
