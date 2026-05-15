# API: MMAPI::Text

Contains localization, textbox, and conversation helpers and hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Text::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [[MMAPI::Text::Enable|API-MMAPI-Text-Enable]]

### Types And Contexts

- [[MMAPI::Text::AfterLocalizedStringContext|API-MMAPI-Text-AfterLocalizedStringContext]]
- [[MMAPI::Text::LocalizedStringContext|API-MMAPI-Text-LocalizedStringContext]]
- [[MMAPI::Text::PlayConversationContext|API-MMAPI-Text-PlayConversationContext]]
- [[MMAPI::Text::PlayTextContext|API-MMAPI-Text-PlayTextContext]]

### Hooks

- [[MMAPI::Text::Hooks::AfterLocalizedString|API-MMAPI-Text-Hooks-AfterLocalizedString]]
- [[MMAPI::Text::Hooks::BeforeLocalizedString|API-MMAPI-Text-Hooks-BeforeLocalizedString]]
- [[MMAPI::Text::Hooks::BeforePlayConversation|API-MMAPI-Text-Hooks-BeforePlayConversation]]
- [[MMAPI::Text::Hooks::BeforePlayText|API-MMAPI-Text-Hooks-BeforePlayText]]

### Functions

- [[MMAPI::Text::CloseTextbox|API-MMAPI-Text-CloseTextbox]]
- [[MMAPI::Text::GetLocalizedString|API-MMAPI-Text-GetLocalizedString]]
- [[MMAPI::Text::PlayConversation|API-MMAPI-Text-PlayConversation]]

