# API: MMAPI::Room::ForEachObjectNode

> [[API Reference|API-Reference]] / [[MMAPI::Room|API-MMAPI-Room]]

Iterates over active room instances that have object nodes.

## Syntax

```cpp
template <typename Callback>
bool ForEachObjectNode(Callback&& callback);
```

## Parameters

#### callback

A callable that accepts `YYTK::CInstance*` and a `YYTK::RValue` object node.

## Usage

```cpp
MMAPI::Room::ForEachObjectNode([](YYTK::CInstance* instance, YYTK::RValue node) {
    // Inspect the object node.
});
```

## Return Value

Returns `true` if the current room was available and iteration ran. Returns `false` otherwise.

## Notes

Instances without object nodes are skipped.
