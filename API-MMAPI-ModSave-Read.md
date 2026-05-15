# API: MMAPI::ModSave::Read

> [[API Reference|API-Reference]] / [[MMAPI::ModSave|API-MMAPI-ModSave]]

Reads this mod's per-save JSON data.

## Syntax

```cpp
nlohmann::json Read(const std::string& save_prefix);
```

## Parameters

#### save_prefix

The stable save identifier for the current save slot.

## Usage

```cpp
nlohmann::json data = MMAPI::ModSave::Read(save_prefix);
bool unlocked = data.value("unlocked", false);
```

## Return Value

Returns the parsed JSON object. Returns an empty JSON object if the file does not exist, the path is unavailable, or the file cannot be parsed.

## Notes

Read failures are logged with [[MMAPI::Log::Error|API-MMAPI-Log-Error]].
