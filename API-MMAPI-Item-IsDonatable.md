# API: MMAPI::Item::IsDonatable

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Returns whether an item can be donated to the museum.

## Syntax

```cpp
bool IsDonatable(int item_id);
```

## Parameters

#### item_id

The item ID to check.

## Usage

```cpp
if (MMAPI::Item::IsDonatable(item_id))
{
    MMAPI::Log::Info("This item can be donated.");
}
```

## Return Value

`true` if the item appears in the museum donation data; otherwise `false`.
