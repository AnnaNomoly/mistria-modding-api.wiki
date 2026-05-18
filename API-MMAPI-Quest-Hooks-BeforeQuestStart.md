# API: MMAPI::Quest::Hooks::BeforeQuestStart

> [[API Reference|API-Reference]] / [[MMAPI::Quest|API-MMAPI-Quest]]

Registers a callback that runs before a quest is started through the game's quest log.

## Syntax

```cpp
MMAPI::Status BeforeQuestStart(void(*callback)(MMAPI::Quest::BeforeQuestStartContext&));
```

## Usage

```cpp
void OnBeforeQuestStart(MMAPI::Quest::BeforeQuestStartContext& ctx)
{
    MMAPI::Log::Info("Started quest: %s", std::string(ctx.GetQuestName()).c_str());
}

MMAPI::Quest::Hooks::BeforeQuestStart(OnBeforeQuestStart);
```

## Return Value

Returns `MMAPI::Status::Success` when the callback is registered, `MMAPI::Status::AlreadyRegistered` if a callback is already registered, or another failure status if setup fails.

## Notes

This hook enables [[MMAPI::Quest|API-MMAPI-Quest]] automatically.

Callbacks are suppressed while a save is loading. The game re-registers active quests during load, and MMAPI filters those events with [[MMAPI::Game::IsLoadingSave|API-MMAPI-Game-IsLoadingSave]] so the hook only reports fresh quest starts.
