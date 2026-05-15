# API: MMAPI::Log::SetFilePath

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Overrides the MMAPI file log path.

## Syntax

```cpp
void SetFilePath(std::filesystem::path path);
```

## Parameters

`path`
: The path to write when the file sink is enabled.

## Usage

> Enum: [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
MMAPI::Log::SetFilePath(ModulePath.parent_path() / "logs" / "MyMod-MMAPI.log");
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);
```

## Return Value

This function does not return a value.

## Notes

By default, MMAPI writes to `<cwd>/mod_data/<mod_name>/logs/MMAPI-<mod_name>.log`.

Call this before the first file log write when you want all file output to use the same custom path. If the file stream is already open, MMAPI closes it and opens the new path on the next file write.
