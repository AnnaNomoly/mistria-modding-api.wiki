# API: MMAPI::Calendar::GetCurrentTimeInSeconds

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Returns the current game clock time in seconds.

This value comes from `global_instance.__clock.time`. It is separate from Calendar unified time.

## Syntax

```cpp
int GetCurrentTimeInSeconds();
```

## Usage

Use this for in-world elapsed clock logic, such as checking whether enough game-clock seconds have passed.

```cpp
int current_time = MMAPI::Calendar::GetCurrentTimeInSeconds();

if (current_time >= start_time + 120)
{
    // Two game-clock minutes have passed.
}
```

> [!TIP]
> Use `MMAPI::Calendar::GetUnifiedTime` for status effect start and finish values. Use `GetCurrentTimeInSeconds` for `global_instance.__clock.time` based clock logic.

## Return Value

Returns `global_instance.__clock.time` as an `int`.

## Notes

This helper is safe to call without `MMAPI::Calendar::Enable()` because it reads the clock global directly.
