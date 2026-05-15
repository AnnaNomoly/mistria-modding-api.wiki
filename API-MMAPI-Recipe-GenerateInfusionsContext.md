# API: MMAPI::Recipe::GenerateInfusionsContext

> [[API Reference|API-Reference]] / [[MMAPI::Recipe|API-MMAPI-Recipe]]

Context passed to [[MMAPI::Recipe::Hooks::AfterGenerateInfusions|API-MMAPI-Recipe-Hooks-AfterGenerateInfusions]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `int GetItemId() const` | The item_id of the recipe whose infusions are being generated, resolved from the script's Self. Returns -1 if Self is null or its `item_id` member is missing. |
| `YYTK::RValue GetInfusions() const` | Returns the infusions array container the game's generate_infusions script produced (the Result of the script). The container has `__count`, `__internal_size`, and `__buffer` members typical of GameMaker dynamic arrays. Mutate via the YYTK module interface if needed. TODO: Reverse-engineer gml_Script_generate_infusions to confirm the exact Result shape and per-entry layout, then tighten this accessor (typed entries, named getters, etc.). |
| `size_t Count() const` | Returns the current number of infusions in the array (live read from `__count`). |
| `void Clear()` | Clears the infusions array, replaces `__buffer` with an empty array and zeroes `__count` / `__internal_size`. Use to suppress all infusions for a recipe. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.
