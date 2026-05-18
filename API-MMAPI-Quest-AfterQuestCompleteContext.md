# API: MMAPI::Quest::AfterQuestCompleteContext

> [[API Reference|API-Reference]] / [[MMAPI::Quest|API-MMAPI-Quest]]

Context passed to [[MMAPI::Quest::Hooks::AfterQuestComplete|API-MMAPI-Quest-Hooks-AfterQuestComplete]] callbacks.

## Methods

```cpp
std::string_view GetQuestName() const;
```

Returns the quest name that was completed.

## Usage

```cpp
void OnAfterQuestComplete(MMAPI::Quest::AfterQuestCompleteContext& ctx)
{
    MMAPI::Log::Info("Quest completed: %s", std::string(ctx.GetQuestName()).c_str());
}
```
