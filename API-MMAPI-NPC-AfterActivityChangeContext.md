# API: MMAPI::NPC::AfterActivityChangeContext

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Context passed to [[MMAPI::NPC::Hooks::AfterActivityChange|API-MMAPI-NPC-Hooks-AfterActivityChange]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::NPC::Ids GetNpc() const` | Returns the NPC whose activity request completed. |
| `std::string_view GetActivityName() const` | Returns the activity name MMAPI believes was assigned. This may be the substitute name if a substitution occurred. |

## Notes

This context is emitted only when MMAPI lets the underlying activity request run. It does not fire after a [[BeforeActivityChange|API-MMAPI-NPC-Hooks-BeforeActivityChange]] callback calls `Deny()`.
