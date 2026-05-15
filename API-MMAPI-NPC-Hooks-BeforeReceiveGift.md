# API: MMAPI::NPC::Hooks::BeforeReceiveGift

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Registers a callback that runs before an NPC receives a gift.

## Syntax

```cpp
MMAPI::Status BeforeReceiveGift(
    void(*callback)(YYTK::CInstance* npc, int item_id)
);
```

## Parameters

`callback`
: A function called with the live NPC instance and the item ID being given.

## Usage

```cpp
void HandleReceiveGift(YYTK::CInstance* npc, int item_id)
{
    // Inspect or react to the incoming gift.
}

MMAPI::NPC::Hooks::BeforeReceiveGift(HandleReceiveGift);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.
