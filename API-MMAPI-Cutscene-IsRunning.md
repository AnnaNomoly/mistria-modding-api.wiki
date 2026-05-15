# API: MMAPI::Cutscene::IsRunning

> [[API Reference|API-Reference]] / [[MMAPI::Cutscene|API-MMAPI-Cutscene]]

Returns whether a Mist cutscene is currently running.

## Syntax

```cpp
bool IsRunning();
```

## Usage

```cpp
if (MMAPI::Cutscene::IsRunning())
{
    return;
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Cutscene::Enable|API-MMAPI-Cutscene-Enable]] to have been called.

## Return Value

`true` if a cutscene is currently running; otherwise `false`.

## Notes

The value is cached from the most recent `is_running@Mist@Mist` call and is cleared when the game returns to the title menu.
