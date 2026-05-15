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

- [`MMAPI::Game::Enable`](API-MMAPI-Game-Enable.md)

### Types And Contexts

- [`MMAPI::Game::AfterStoreMenuAddItemContext`](API-MMAPI-Game-AfterStoreMenuAddItemContext.md)
- [`MMAPI::Game::BeforeErrorContext`](API-MMAPI-Game-BeforeErrorContext.md)
- [`MMAPI::Game::LoadGameContext`](API-MMAPI-Game-LoadGameContext.md)
- [`MMAPI::Game::PlayAudioContext`](API-MMAPI-Game-PlayAudioContext.md)
- [`MMAPI::Game::SaveGameContext`](API-MMAPI-Game-SaveGameContext.md)
- [`MMAPI::Game::XpValues`](API-MMAPI-Game-XpValues.md)

### Hooks

- [`MMAPI::Game::Hooks::AfterEndDay`](API-MMAPI-Game-Hooks-AfterEndDay.md)
- [`MMAPI::Game::Hooks::AfterGameActive`](API-MMAPI-Game-Hooks-AfterGameActive.md)
- [`MMAPI::Game::Hooks::AfterJournalMenuClose`](API-MMAPI-Game-Hooks-AfterJournalMenuClose.md)
- [`MMAPI::Game::Hooks::AfterJournalMenuOpen`](API-MMAPI-Game-Hooks-AfterJournalMenuOpen.md)
- [`MMAPI::Game::Hooks::AfterLoadGame`](API-MMAPI-Game-Hooks-AfterLoadGame.md)
- [`MMAPI::Game::Hooks::AfterStoreMenuAddItem`](API-MMAPI-Game-Hooks-AfterStoreMenuAddItem.md)
- [`MMAPI::Game::Hooks::AfterStoreMenuClose`](API-MMAPI-Game-Hooks-AfterStoreMenuClose.md)
- [`MMAPI::Game::Hooks::AfterStoreMenuOpen`](API-MMAPI-Game-Hooks-AfterStoreMenuOpen.md)
- [`MMAPI::Game::Hooks::BeforeError`](API-MMAPI-Game-Hooks-BeforeError.md)
- [`MMAPI::Game::Hooks::BeforeNewDay`](API-MMAPI-Game-Hooks-BeforeNewDay.md)
- [`MMAPI::Game::Hooks::BeforePlayAudio`](API-MMAPI-Game-Hooks-BeforePlayAudio.md)
- [`MMAPI::Game::Hooks::BeforeSaveGame`](API-MMAPI-Game-Hooks-BeforeSaveGame.md)
- [`MMAPI::Game::Hooks::BeforeSetupMainScreen`](API-MMAPI-Game-Hooks-BeforeSetupMainScreen.md)

### Functions

- [`MMAPI::Game::CreateNotification`](API-MMAPI-Game-CreateNotification.md)
- [`MMAPI::Game::CurrentRoomNameContains`](API-MMAPI-Game-CurrentRoomNameContains.md)
- [`MMAPI::Game::ForEachXpValue`](API-MMAPI-Game-ForEachXpValue.md)
- [`MMAPI::Game::GetCurrentRoomName`](API-MMAPI-Game-GetCurrentRoomName.md)
- [`MMAPI::Game::GetCurrentTimeInSeconds`](API-MMAPI-Game-GetCurrentTimeInSeconds.md)
- [`MMAPI::Game::GetXpValue`](API-MMAPI-Game-GetXpValue.md)
- [`MMAPI::Game::IsCurrentRoom`](API-MMAPI-Game-IsCurrentRoom.md)
- [`MMAPI::Game::IsPaused`](API-MMAPI-Game-IsPaused.md)
- [`MMAPI::Game::IsRoomReady`](API-MMAPI-Game-IsRoomReady.md)
- [`MMAPI::Game::SellShippingBinItems`](API-MMAPI-Game-SellShippingBinItems.md)
- [`MMAPI::Game::StopSceneAudio`](API-MMAPI-Game-StopSceneAudio.md)
- [`MMAPI::Game::WindowHasFocus`](API-MMAPI-Game-WindowHasFocus.md)

