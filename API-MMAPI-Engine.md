# API: MMAPI::Engine

Contains low-level GameMaker engine helpers.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

This namespace does not expose `Enable()`. Use it after `MMAPI::Initialize` when the function touches YYTK or game state.

## Pages

### Types And Contexts

- [[MMAPI::Engine::AssetType|API-MMAPI-Engine-AssetType]]

### Drawing

- [[MMAPI::Engine::DrawRectangle|API-MMAPI-Engine-DrawRectangle]]
- [[MMAPI::Engine::DrawSetColor|API-MMAPI-Engine-DrawSetColor]]
- [[MMAPI::Engine::DrawSprite|API-MMAPI-Engine-DrawSprite]]

### Input And Window

- [[MMAPI::Engine::GetMouseX|API-MMAPI-Engine-GetMouseX]]
- [[MMAPI::Engine::GetMouseY|API-MMAPI-Engine-GetMouseY]]
- [[MMAPI::Engine::GetWindowHeight|API-MMAPI-Engine-GetWindowHeight]]
- [[MMAPI::Engine::GetWindowWidth|API-MMAPI-Engine-GetWindowWidth]]
- [[MMAPI::Engine::WindowHasFocus|API-MMAPI-Engine-WindowHasFocus]]

### Instances And Layers

- [[MMAPI::Engine::InstanceCreateLayer|API-MMAPI-Engine-InstanceCreateLayer]]
- [[MMAPI::Engine::InstanceVariableGet|API-MMAPI-Engine-InstanceVariableGet]]
- [[MMAPI::Engine::InstanceVariableSet|API-MMAPI-Engine-InstanceVariableSet]]
- [[MMAPI::Engine::LayerExists|API-MMAPI-Engine-LayerExists]]

### Structs And Globals

- [[MMAPI::Engine::GlobalVariableExists|API-MMAPI-Engine-GlobalVariableExists]]
- [[MMAPI::Engine::GlobalVariableGet|API-MMAPI-Engine-GlobalVariableGet]]
- [[MMAPI::Engine::GlobalVariableSet|API-MMAPI-Engine-GlobalVariableSet]]
- [[MMAPI::Engine::IsNumeric|API-MMAPI-Engine-IsNumeric]]
- [[MMAPI::Engine::IsObject|API-MMAPI-Engine-IsObject]]
- [[MMAPI::Engine::PlaySoundEffect|API-MMAPI-Engine-PlaySoundEffect]]
- [[MMAPI::Engine::StopSoundEffect|API-MMAPI-Engine-StopSoundEffect]]
- [[MMAPI::Engine::StructVariableExists|API-MMAPI-Engine-StructVariableExists]]
- [[MMAPI::Engine::StructVariableGet|API-MMAPI-Engine-StructVariableGet]]
- [[MMAPI::Engine::StructVariableRemove|API-MMAPI-Engine-StructVariableRemove]]
- [[MMAPI::Engine::StructVariableSet|API-MMAPI-Engine-StructVariableSet]]

### Assets And Audio

- [[MMAPI::Engine::AssetGetIndex|API-MMAPI-Engine-AssetGetIndex]]
- [[MMAPI::Engine::AudioIsPlaying|API-MMAPI-Engine-AudioIsPlaying]]
- [[MMAPI::Engine::PlaySoundEffect|API-MMAPI-Engine-PlaySoundEffect]]
- [[MMAPI::Engine::StopSoundEffect|API-MMAPI-Engine-StopSoundEffect]]

### Value Helpers

- [[MMAPI::Engine::IsNumeric|API-MMAPI-Engine-IsNumeric]]
- [[MMAPI::Engine::IsObject|API-MMAPI-Engine-IsObject]]

