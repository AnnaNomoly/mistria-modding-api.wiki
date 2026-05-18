# API: MMAPI::Quest::GetActiveQuests

> [[API Reference|API-Reference]] / [[MMAPI::Quest|API-MMAPI-Quest]]

Returns the names of quests currently in the active quest log.

## Syntax

```cpp
std::vector<std::string> GetActiveQuests();
```

## Usage

```cpp
for (const std::string& quest_name : MMAPI::Quest::GetActiveQuests())
{
    MMAPI::Log::Info("Active quest: %s", quest_name.c_str());
}
```

## Return Value

Returns active quest names, or an empty vector if the quest log is not available or has no active quests.

## Notes

This helper reads `globalInstance.__quest_log.active.inner` directly and does not require [[MMAPI::Quest::Enable|API-MMAPI-Quest-Enable]].
