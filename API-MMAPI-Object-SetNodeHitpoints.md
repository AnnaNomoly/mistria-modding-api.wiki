# API: MMAPI::Object::SetNodeHitpoints

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Sets node hitpoints on an object or node.

## Syntax

```cpp
bool SetNodeHitpoints(YYTK::RValue object_or_node, int hitpoints);
bool SetNodeHitpoints(YYTK::CInstance* instance, int hitpoints);
```

## Parameters

#### object_or_node

The object, node, or object renderer value to modify.

#### instance

The live object renderer instance to modify.

#### hitpoints

The new hitpoints value.

## Usage

```cpp
if (MMAPI::Object::SetNodeHitpoints(instance, 1))
{
    MMAPI::Log::Info("Hitpoints updated.");
}
```

## Return Value

`true` if hitpoints were found and updated; otherwise `false`.
