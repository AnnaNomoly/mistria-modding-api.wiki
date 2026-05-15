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

- [`MMAPI::Text::Enable`](API-MMAPI-Text-Enable.md)

### Types And Contexts

- [`MMAPI::Text::AfterLocalizedStringContext`](API-MMAPI-Text-AfterLocalizedStringContext.md)
- [`MMAPI::Text::LocalizedStringContext`](API-MMAPI-Text-LocalizedStringContext.md)
- [`MMAPI::Text::PlayConversationContext`](API-MMAPI-Text-PlayConversationContext.md)
- [`MMAPI::Text::PlayTextContext`](API-MMAPI-Text-PlayTextContext.md)

### Hooks

- [`MMAPI::Text::Hooks::AfterLocalizedString`](API-MMAPI-Text-Hooks-AfterLocalizedString.md)
- [`MMAPI::Text::Hooks::BeforeLocalizedString`](API-MMAPI-Text-Hooks-BeforeLocalizedString.md)
- [`MMAPI::Text::Hooks::BeforePlayConversation`](API-MMAPI-Text-Hooks-BeforePlayConversation.md)
- [`MMAPI::Text::Hooks::BeforePlayText`](API-MMAPI-Text-Hooks-BeforePlayText.md)

### Functions

- [`MMAPI::Text::CloseTextbox`](API-MMAPI-Text-CloseTextbox.md)
- [`MMAPI::Text::GetLocalizedString`](API-MMAPI-Text-GetLocalizedString.md)
- [`MMAPI::Text::PlayConversation`](API-MMAPI-Text-PlayConversation.md)

