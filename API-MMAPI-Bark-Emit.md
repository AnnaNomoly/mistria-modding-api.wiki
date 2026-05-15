# API: MMAPI::Bark::Emit

> [[API Reference|API-Reference]] / [[MMAPI::Bark|API-MMAPI-Bark]]

Emits a bark (voiced dialogue bubble) over Ari with the given icon. MMAPI resolves the BarkEmitter Self and the `obj_ari` instance, so callers do not need to pass Self/Other.

## Syntax

> Enum: [[MMAPI::Bark::Icons|API-MMAPI-Bark-Icons]]

```cpp
bool Emit(MMAPI::Bark::Icons icon, int bark_type = 0);
```

## Parameters

`icon`
: The bark icon to display. See [[MMAPI::Bark::Icons|API-MMAPI-Bark-Icons]].

`bark_type`
: An engine-specific bark type code. Defaults to 0; most callers can leave this alone.

## Usage

> Enum: [[MMAPI::Bark::Icons|API-MMAPI-Bark-Icons]]

```cpp
// React to a trap trigger.
MMAPI::Bark::Emit(MMAPI::Bark::Icons::ExclamationMark);
```

> [!IMPORTANT]
> Requires [[MMAPI::Bark::Enable|API-MMAPI-Bark-Enable]] to have been called, the BarkEmitter script to have fired at least once this session (happens once at game-load), and `obj_ari` to have been registered (happens once Ari ticks after game-load).

## Return Value

`true` if the bark was emitted; `false` if either the BarkEmitter or `obj_ari` context was unavailable.
