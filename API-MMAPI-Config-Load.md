# API: MMAPI::Config::Load

> [[API Reference|API-Reference]] / [[MMAPI::Config|API-MMAPI-Config]]

Loads a JSON config file from disk.

## Syntax

```cpp
nlohmann::json Load(const std::filesystem::path& path);
```

## Parameters

#### path

The config file path to read.

## Usage

```cpp
std::filesystem::path path = MMAPI::Config::GetConfigPath("MyMod");
nlohmann::json config = MMAPI::Config::Load(path);
```

## Return Value

Returns the parsed JSON object. Returns an empty JSON object if the file does not exist or cannot be parsed.

## Notes

This helper does not log parse failures.
