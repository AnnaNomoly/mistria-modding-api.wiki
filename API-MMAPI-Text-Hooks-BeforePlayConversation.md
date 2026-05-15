# API: MMAPI::Text::Hooks::BeforePlayConversation

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Registers a callback that runs before the game plays a conversation.

## Syntax

```cpp
MMAPI::Status BeforePlayConversation(
    void(*callback)(MMAPI::Text::PlayConversationContext&)
);
```

## Context

The callback receives [[MMAPI::Text::PlayConversationContext|API-MMAPI-Text-PlayConversationContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetKey()` | Returns the conversation localization key the game is about to play. |
| `ctx.SetKey(key)` | Replaces the conversation key before the game processes it. |
| `ctx.Cancel()` | Prevents this conversation from playing. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Text::PlayConversationContext|API-MMAPI-Text-PlayConversationContext]]. Use `ctx.SetKey()` to redirect to a different conversation, or `ctx.Cancel()` to suppress it.

## Usage

```cpp
void HandlePlayConversation(MMAPI::Text::PlayConversationContext& ctx)
{
    if (ctx.GetKey() == "Conversations/intro/skip_me")
        ctx.Cancel();
}

MMAPI::Text::Hooks::BeforePlayConversation(HandlePlayConversation);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
