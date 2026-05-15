# API: MMAPI::Recipe::IsUnlocked

Returns true if Ari has unlocked the recipe for the given item ID.

## Syntax

```cpp
bool IsUnlocked(int item_id);
```

## Parameters

#### item_id

The item ID for the recipe to check.

## Usage

```cpp
if (!MMAPI::Recipe::IsUnlocked(1234))
{
    // Recipe reward is still available.
}
```

## Return Value

Returns `true` if the recipe is unlocked; otherwise returns `false`.
