# API: MMAPI::Quest::Hooks::AfterQuestComplete

> [[API Reference|API-Reference]] / [[MMAPI::Quest|API-MMAPI-Quest]]

Registers a callback that runs after a quest is completed through the game's quest log.

## Syntax

```cpp
MMAPI::Status AfterQuestComplete(void(*callback)(MMAPI::Quest::AfterQuestCompleteContext&));
```

## Usage

```cpp
void OnAfterQuestComplete(MMAPI::Quest::AfterQuestCompleteContext& ctx)
{
    MMAPI::Log::Info("Completed quest: %s", std::string(ctx.GetQuestName()).c_str());
}

MMAPI::Quest::Hooks::AfterQuestComplete(OnAfterQuestComplete);
```

## Return Value

Returns `MMAPI::Status::Success` when the callback is registered, `MMAPI::Status::AlreadyRegistered` if a callback is already registered, or another failure status if setup fails.

## Notes

This hook enables [[MMAPI::Quest|API-MMAPI-Quest]] automatically.
