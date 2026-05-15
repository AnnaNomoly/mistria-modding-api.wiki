# API: MMAPI::Room::ForEachActiveInstance

> [[API Reference|API-Reference]] / [[MMAPI::Room|API-MMAPI-Room]]

Iterates over every active instance in the current room.

## Syntax

```cpp
template <typename Callback>
bool ForEachActiveInstance(Callback&& callback);
```

## Parameters

#### callback

A callable that accepts `YYTK::CInstance*`.

## Usage

```cpp
MMAPI::Room::ForEachActiveInstance([](YYTK::CInstance* instance) {
    // Inspect the active instance.
});
```

## Return Value

Returns `true` if the current room was available and iteration ran. Returns `false` otherwise.

## Notes

Use this after MMAPI has been initialized and the current room is available.
