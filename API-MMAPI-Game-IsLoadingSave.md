# API: MMAPI::Game::IsLoadingSave

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Returns whether the game is currently inside the `load_game` script.

## Syntax

```cpp
bool IsLoadingSave();
```

## Usage

Use this from hooks that can fire as side effects of save loading, when you need to distinguish load-time replay from a genuine player action.

```cpp
void OnQuestStart(MMAPI::Quest::BeforeQuestStartContext& ctx)
{
    if (MMAPI::Game::IsLoadingSave())
        return;

    MMAPI::Log::Info("Fresh quest start: %s", std::string(ctx.GetQuestName()).c_str());
}
```

## Return Value

`true` while MMAPI's `load_game` hook is running the original game script; otherwise `false`.

## Notes

Requires [[MMAPI::Game::Enable|API-MMAPI-Game-Enable]] to maintain the flag.

This is intentionally a short-lived load-stack signal, not a general "the save has loaded" or "the game is active" signal. For session-ready logic, use [[MMAPI::Game::Hooks::AfterGameActive|API-MMAPI-Game-Hooks-AfterGameActive]].
