# API: MMAPI::Item::ForEachItem

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Invokes a callback for every item ID in `globalInstance.__item_data`.

## Syntax

```cpp
template <typename Fn>
void ForEachItem(Fn fn);
```

## Parameters

#### fn

A callable invoked as `fn(item_id)` for each item ID.

## Usage

```cpp
MMAPI::Item::ForEachItem([](int item_id)
{
    YYTK::RValue name = MMAPI::Item::GetInternalName(item_id);
    if (name.m_Kind == YYTK::VALUE_STRING)
    {
        MMAPI::Log::Info("Item: %s", name.ToString().c_str());
    }
});
```
