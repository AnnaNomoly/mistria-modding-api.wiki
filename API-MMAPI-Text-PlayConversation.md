# API: MMAPI::Text::PlayConversation

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Plays a conversation by localization key. MMAPI uses Ari's live game context, so callers do not need to pass Self/Other.

## Syntax

```cpp
bool PlayConversation(const std::string& conversation_key);
```

## Parameters

`conversation_key`
: The conversation localization key to play.

## Usage

```cpp
MMAPI::Text::PlayConversation("Conversations/Mods/MyMod/welcome");
```

> [!IMPORTANT]
> Requires [[MMAPI::Text::Enable|API-MMAPI-Text-Enable]] to have been called, and `obj_ari` to have been registered (happens automatically once Ari ticks after game-load, i.e. the player has loaded a save and the world is running).

## Return Value

`true` if the conversation script was invoked; `false` if no Ari context has been latched yet (mod just initialized, player still at title menu, etc.).
