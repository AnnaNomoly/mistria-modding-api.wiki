# API: MMAPI::Quest::GetCurrentStage

> [[API Reference|API-Reference]] / [[MMAPI::Quest|API-MMAPI-Quest]]

Returns the current stage of an active quest.

## Syntax

```cpp
int GetCurrentStage(const std::string& quest_name);
```

## Usage

```cpp
int stage = MMAPI::Quest::GetCurrentStage("request_for_haybale");
if (stage >= 0)
{
    MMAPI::Log::Info("Quest stage: %d", stage);
}
```

## Return Value

Returns the current 0-indexed stage, or `-1` if the quest is not active or the stage cannot be read.

## Notes

This helper reads the active quest log directly and does not require [[MMAPI::Quest::Enable|API-MMAPI-Quest-Enable]].
