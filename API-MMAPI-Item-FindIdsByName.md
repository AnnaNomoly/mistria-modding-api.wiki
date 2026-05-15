# API: MMAPI::Item::FindIdsByName

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Finds item IDs by internal name or localized display name.

## Syntax

```cpp
std::vector<int> FindIdsByName(const std::vector<std::string>& names);
```

## Parameters

#### names

The names to match. Each entry is compared case-insensitively against an item's internal recipe key and localized display name.

## Usage

```cpp
std::vector<int> ids = MMAPI::Item::FindIdsByName({ "Stone", "ore_stone" });
for (int item_id : ids)
{
    MMAPI::Log::Info("Matched item ID: %d", item_id);
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Item::Enable|API-MMAPI-Item-Enable]] to have been called.

## Return Value

All matching item IDs. A single item that matches multiple names appears once.
