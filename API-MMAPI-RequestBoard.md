# API: MMAPI::RequestBoard

Request board state helpers and request accept hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::RequestBoard::Enable()` before registering request accept hooks. Read-only helpers that inspect request board state do not require `Enable()`, but they still need game state to be initialized.

## Pages

### Setup

- [[MMAPI::RequestBoard::Enable|API-MMAPI-RequestBoard-Enable]]

### Types And Contexts

- [[MMAPI::RequestBoard::AfterAcceptRequestContext|API-MMAPI-RequestBoard-AfterAcceptRequestContext]]
- [[MMAPI::RequestBoard::BeforeAcceptRequestContext|API-MMAPI-RequestBoard-BeforeAcceptRequestContext]]

### Hooks

- [[MMAPI::RequestBoard::Hooks::AfterAcceptRequest|API-MMAPI-RequestBoard-Hooks-AfterAcceptRequest]]
- [[MMAPI::RequestBoard::Hooks::BeforeAcceptRequest|API-MMAPI-RequestBoard-Hooks-BeforeAcceptRequest]]

### Functions

- [[MMAPI::RequestBoard::GetActiveRequestIds|API-MMAPI-RequestBoard-GetActiveRequestIds]]
- [[MMAPI::RequestBoard::HasActiveRequests|API-MMAPI-RequestBoard-HasActiveRequests]]
- [[MMAPI::RequestBoard::HasEntry|API-MMAPI-RequestBoard-HasEntry]]
- [[MMAPI::RequestBoard::IsRequestRead|API-MMAPI-RequestBoard-IsRequestRead]]
