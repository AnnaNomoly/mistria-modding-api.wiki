# API: MMAPI::Config::GetConfigPath

> [[API Reference|API-Reference]] / [[MMAPI::Config|API-MMAPI-Config]]

Returns the standard config file path for a mod.

## Syntax

```cpp
std::filesystem::path GetConfigPath(const std::string& mod_name);
```

## Parameters

#### mod_name

The mod name used for both the config directory and file name.

## Usage

```cpp
std::filesystem::path path = MMAPI::Config::GetConfigPath("MyMod");
```

## Return Value

Returns `<cwd>/mod_data/<mod_name>/<mod_name>.json`.

## Notes

The parent directory is created if it does not already exist.
