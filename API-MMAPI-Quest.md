# API: MMAPI::Quest

Quest log state helpers and quest start/complete hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Quest::Enable()` before registering quest hooks. Read-only helpers that inspect the active quest log do not require `Enable()`, but they still need game state to be initialized.

## Pages

### Setup

- [[MMAPI::Quest::Enable|API-MMAPI-Quest-Enable]]

### Types And Contexts

- [[MMAPI::Quest::AfterQuestCompleteContext|API-MMAPI-Quest-AfterQuestCompleteContext]]
- [[MMAPI::Quest::BeforeQuestStartContext|API-MMAPI-Quest-BeforeQuestStartContext]]
- [[MMAPI::Quest::State|API-MMAPI-Quest-State]]

### Hooks

- [[MMAPI::Quest::Hooks::AfterQuestComplete|API-MMAPI-Quest-Hooks-AfterQuestComplete]]
- [[MMAPI::Quest::Hooks::BeforeQuestStart|API-MMAPI-Quest-Hooks-BeforeQuestStart]]

### Functions

- [[MMAPI::Quest::GetActiveQuests|API-MMAPI-Quest-GetActiveQuests]]
- [[MMAPI::Quest::GetCurrentStage|API-MMAPI-Quest-GetCurrentStage]]
- [[MMAPI::Quest::IsActive|API-MMAPI-Quest-IsActive]]
