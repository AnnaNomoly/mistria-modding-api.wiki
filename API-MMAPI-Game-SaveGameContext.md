# API: MMAPI::Game::SaveGameContext

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Context passed to [[MMAPI::Game::Hooks::BeforeSaveGame|API-MMAPI-Game-Hooks-BeforeSaveGame]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetSavePath() const` | Returns the absolute path the game is about to save to (the script's Arguments[0]). Empty if Arguments[0] was unavailable or not a string. Note that the game emits save_game with a placeholder path containing "undefined" before a brand-new save has actually committed to disk, prefer GetSavePrefix() over parsing this directly. |
| `std::string GetSavePrefix() const` | Returns the stable per-save identifier extracted from the save path (the segment between the first and last hyphens in the filename). Useful as the key for per-save mod data files. Empty when the path is a placeholder ("undefined") or malformed, callers can treat an empty result as "save isn't ready to be keyed yet". |
| `void Cancel()` | Prevents the current `save_game` call from running. Use sparingly, since this blocks the game save itself. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
