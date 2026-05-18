# API: MMAPI::Quest::BeforeQuestStartContext

> [[API Reference|API-Reference]] / [[MMAPI::Quest|API-MMAPI-Quest]]

Context passed to [[MMAPI::Quest::Hooks::BeforeQuestStart|API-MMAPI-Quest-Hooks-BeforeQuestStart]] callbacks.

## Methods

```cpp
std::string_view GetQuestName() const;
```

Returns the quest name being started.

## Usage

```cpp
void OnBeforeQuestStart(MMAPI::Quest::BeforeQuestStartContext& ctx)
{
    MMAPI::Log::Info("Quest starting: %s", std::string(ctx.GetQuestName()).c_str());
}
```
