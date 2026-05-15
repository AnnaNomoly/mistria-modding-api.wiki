# API: MMAPI::Game::LoadGameContext

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Context passed to [[MMAPI::Game::Hooks::AfterLoadGame|API-MMAPI-Game-Hooks-AfterLoadGame]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetSavePath() const` | Returns the absolute path of the save file the game just loaded, read from `Arguments[0].save_path` (the load_game script's input struct). Empty if the member was missing or not a string. |
| `std::string GetSavePrefix() const` | Returns the stable per-save identifier extracted from the save path (the segment between the first and last hyphens in the filename). Useful as the key for per-save mod data files. Empty when the path is malformed. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
