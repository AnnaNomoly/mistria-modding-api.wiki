# API: MMAPI::Quest::IsActive

> [[API Reference|API-Reference]] / [[MMAPI::Quest|API-MMAPI-Quest]]

Returns whether a quest is currently in the active quest log.

## Syntax

```cpp
bool IsActive(const std::string& quest_name);
```

## Usage

```cpp
if (MMAPI::Quest::IsActive("request_for_haybale"))
{
    MMAPI::Log::Info("Haybale request is active");
}
```

## Return Value

Returns `true` if `quest_name` is currently active; otherwise `false`.

## Notes

This helper reads `globalInstance.__quest_log.active.inner` directly and does not require [[MMAPI::Quest::Enable|API-MMAPI-Quest-Enable]].
