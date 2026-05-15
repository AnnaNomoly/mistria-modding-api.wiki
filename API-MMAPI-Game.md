# API: MMAPI::Game

Contains general game lifecycle, room, audio, save/load, and notification helpers.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Game::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [[MMAPI::Game::Enable|API-MMAPI-Game-Enable]]

### Types And Contexts

- [[MMAPI::Game::AfterStoreMenuAddItemContext|API-MMAPI-Game-AfterStoreMenuAddItemContext]]
- [[MMAPI::Game::BeforeErrorContext|API-MMAPI-Game-BeforeErrorContext]]
- [[MMAPI::Game::LoadGameContext|API-MMAPI-Game-LoadGameContext]]
- [[MMAPI::Game::PlayAudioContext|API-MMAPI-Game-PlayAudioContext]]
- [[MMAPI::Game::SaveGameContext|API-MMAPI-Game-SaveGameContext]]
- [[MMAPI::Game::XpValues|API-MMAPI-Game-XpValues]]

### Hooks

- [[MMAPI::Game::Hooks::AfterEndDay|API-MMAPI-Game-Hooks-AfterEndDay]]
- [[MMAPI::Game::Hooks::AfterGameActive|API-MMAPI-Game-Hooks-AfterGameActive]]
- [[MMAPI::Game::Hooks::AfterJournalMenuClose|API-MMAPI-Game-Hooks-AfterJournalMenuClose]]
- [[MMAPI::Game::Hooks::AfterJournalMenuOpen|API-MMAPI-Game-Hooks-AfterJournalMenuOpen]]
- [[MMAPI::Game::Hooks::AfterLoadGame|API-MMAPI-Game-Hooks-AfterLoadGame]]
- [[MMAPI::Game::Hooks::AfterStoreMenuAddItem|API-MMAPI-Game-Hooks-AfterStoreMenuAddItem]]
- [[MMAPI::Game::Hooks::AfterStoreMenuClose|API-MMAPI-Game-Hooks-AfterStoreMenuClose]]
- [[MMAPI::Game::Hooks::AfterStoreMenuOpen|API-MMAPI-Game-Hooks-AfterStoreMenuOpen]]
- [[MMAPI::Game::Hooks::BeforeError|API-MMAPI-Game-Hooks-BeforeError]]
- [[MMAPI::Game::Hooks::BeforeNewDay|API-MMAPI-Game-Hooks-BeforeNewDay]]
- [[MMAPI::Game::Hooks::BeforePlayAudio|API-MMAPI-Game-Hooks-BeforePlayAudio]]
- [[MMAPI::Game::Hooks::BeforeSaveGame|API-MMAPI-Game-Hooks-BeforeSaveGame]]
- [[MMAPI::Game::Hooks::BeforeSetupMainScreen|API-MMAPI-Game-Hooks-BeforeSetupMainScreen]]

### Functions

- [[MMAPI::Game::CreateNotification|API-MMAPI-Game-CreateNotification]]
- [[MMAPI::Game::CurrentRoomNameContains|API-MMAPI-Game-CurrentRoomNameContains]]
- [[MMAPI::Game::ForEachXpValue|API-MMAPI-Game-ForEachXpValue]]
- [[MMAPI::Game::GetCurrentRoomName|API-MMAPI-Game-GetCurrentRoomName]]
- [[MMAPI::Game::GetCurrentTimeInSeconds|API-MMAPI-Game-GetCurrentTimeInSeconds]]
- [[MMAPI::Game::GetXpValue|API-MMAPI-Game-GetXpValue]]
- [[MMAPI::Game::IsCurrentRoom|API-MMAPI-Game-IsCurrentRoom]]
- [[MMAPI::Game::IsPaused|API-MMAPI-Game-IsPaused]]
- [[MMAPI::Game::IsRoomReady|API-MMAPI-Game-IsRoomReady]]
- [[MMAPI::Game::SellShippingBinItems|API-MMAPI-Game-SellShippingBinItems]]
- [[MMAPI::Game::StopSceneAudio|API-MMAPI-Game-StopSceneAudio]]
- [[MMAPI::Game::WindowHasFocus|API-MMAPI-Game-WindowHasFocus]]

