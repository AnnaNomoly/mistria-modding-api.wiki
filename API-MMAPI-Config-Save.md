# API: MMAPI::Config::Save

> [[API Reference|API-Reference]] / [[MMAPI::Config|API-MMAPI-Config]]

Writes a JSON config file to disk.

## Syntax

```cpp
void Save(const std::filesystem::path& path, const nlohmann::json& data);
```

## Parameters

#### path

The config file path to write.

#### data

The JSON data to save.

## Usage

```cpp
nlohmann::json config;
config["enabled"] = true;

MMAPI::Config::Save(MMAPI::Config::GetConfigPath("MyMod"), config);
```

## Return Value

This function does not return a value.

## Notes

The file is written with 4-space indentation.
