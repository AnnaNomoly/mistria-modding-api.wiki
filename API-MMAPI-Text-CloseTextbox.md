# API: MMAPI::Text::CloseTextbox

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Begins closing the current textbox. MMAPI uses the live TextboxMenu from the most recent `play_text@TextboxMenu@TextboxMenu` call, so callers do not need to pass Self/Other.

## Syntax

```cpp
bool CloseTextbox();
```

## Usage

```cpp
// Programmatically dismiss an open textbox from anywhere.
MMAPI::Text::CloseTextbox();
```

> [!IMPORTANT]
> Requires [[MMAPI::Text::Enable|API-MMAPI-Text-Enable]] to have been called, and at least one textbox to have been played by the game (the latch is populated from the `play_text` hook the first time any textbox displays).

## Return Value

`true` if the close script was invoked; `false` if no TextboxMenu has been observed yet this session.
