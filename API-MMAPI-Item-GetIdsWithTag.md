# API: MMAPI::Item::GetIdsWithTag

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Gets all item IDs whose item data contains the given tag.

## Syntax

```cpp
std::vector<int> GetIdsWithTag(const std::string& tag);
```

## Parameters

#### tag

The item tag to search for.

## Usage

```cpp
std::vector<int> weapon_ids = MMAPI::Item::GetIdsWithTag("weapon");
```

## Return Value

Returns a vector containing every matching item ID. Returns an empty vector if no items match.
