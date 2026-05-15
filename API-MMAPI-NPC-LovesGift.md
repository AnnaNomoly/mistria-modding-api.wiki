# API: MMAPI::NPC::LovesGift

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Returns true if the NPC loves the given item as a gift.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
bool LovesGift(
    MMAPI::NPC::Ids npc,
    int item_id
);
```

## Parameters

#### npc

The NPC to check.

#### item_id

The item ID to check.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
YYTK::RValue item_id = MMAPI::Item::GetIdFromInternalName("coffee");
if (item_id.m_Kind != YYTK::VALUE_UNDEFINED &&
    MMAPI::NPC::LovesGift(MMAPI::NPC::Ids::Reina, static_cast<int>(item_id.ToInt64())))
{
    // Reina loves coffee.
}
```

## Return Value

Returns `true` if the NPC loves the item. Returns `false` if the NPC is not found or the item is not in the loved gifts list.
