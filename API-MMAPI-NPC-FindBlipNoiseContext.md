# API: MMAPI::NPC::FindBlipNoiseContext

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Context passed to [[MMAPI::NPC::Hooks::AfterFindBlipNoise|API-MMAPI-NPC-Hooks-AfterFindBlipNoise]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetAudioAssetName() const` | Returns the audio asset name the game's `find_npc_blip_noise` script resolved (e.g. "SoundEffects/NPCs/Vocal/TextBlipPriestess"). |
| `void SetAudioAssetName(std::string audio_asset_name)` | Overrides the audio asset name the game will use for this NPC's text blip. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
