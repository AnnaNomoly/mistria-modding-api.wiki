# API: MMAPI::Room::ForEachObjectNodeWhere

> [[API Reference|API-Reference]] / [[MMAPI::Room|API-MMAPI-Room]]

Iterates over active room object nodes that match a predicate.

## Syntax

```cpp
template <typename Predicate, typename Callback>
bool ForEachObjectNodeWhere(Predicate&& predicate, Callback&& callback);
```

## Parameters

#### predicate

A callable that accepts `YYTK::CInstance*` and a `YYTK::RValue` object node, and returns `bool`.

#### callback

A callable that accepts `YYTK::CInstance*` and a `YYTK::RValue` object node.

## Usage

```cpp
MMAPI::Room::ForEachObjectNodeWhere(
    [](YYTK::CInstance* instance, YYTK::RValue node) {
        YYTK::RValue object_id = MMAPI::Object::GetObjectId(node);
        if (object_id.m_Kind == YYTK::VALUE_UNDEFINED)
            return false;

        YYTK::RValue internal_name = MMAPI::Object::GetInternalName(
            static_cast<int>(object_id.ToInt64())
        );

        return internal_name.m_Kind == YYTK::VALUE_STRING &&
            internal_name.ToString() == "my_object";
    },
    [](YYTK::CInstance* instance, YYTK::RValue node) {
        // Matching object node.
    }
);
```

## Return Value

Returns `true` if the current room was available and iteration ran. Returns `false` otherwise.
