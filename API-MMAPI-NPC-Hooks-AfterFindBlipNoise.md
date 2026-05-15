# API: MMAPI::NPC::Hooks::AfterFindBlipNoise

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Registers a callback that runs after the game's `find_npc_blip_noise` script. The script resolves which audio asset to play for an NPC's text-blip noise; the callback lets a mod read that asset name and override it (for example, retarget a character to a different voice under specific conditions).

## Syntax

```cpp
MMAPI::Status AfterFindBlipNoise(
    void(*callback)(MMAPI::NPC::FindBlipNoiseContext&)
);
```

## Context

The callback receives [[MMAPI::NPC::FindBlipNoiseContext|API-MMAPI-NPC-FindBlipNoiseContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetAudioAssetName()` | Returns the audio asset name the game resolved for the NPC text blip. |
| `ctx.SetAudioAssetName(name)` | Replaces the audio asset name the game receives. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::NPC::FindBlipNoiseContext|API-MMAPI-NPC-FindBlipNoiseContext]]. Use `ctx.GetAudioAssetName()` to read the game-computed audio asset name (e.g. `"SoundEffects/NPCs/Vocal/TextBlipPriestess"`), and `ctx.SetAudioAssetName(...)` to override it. Only fires when the original returned a string Result.

## Usage

```cpp
void HandleFindBlipNoise(MMAPI::NPC::FindBlipNoiseContext& ctx)
{
    if (!MMAPI::Dungeon::IsCurrentRoomDungeonFloor())
        return;

    std::string_view current = ctx.GetAudioAssetName();
    if (current == "SoundEffects/NPCs/Vocal/TextBlipSeridiaHuman"
        || current == "SoundEffects/NPCs/Vocal/TextBlipPriestess")
    {
        ctx.SetAudioAssetName("SoundEffects/NPCs/Vocal/TextBlipHeadPriestess");
    }
}

MMAPI::NPC::Hooks::AfterFindBlipNoise(HandleFindBlipNoise);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
