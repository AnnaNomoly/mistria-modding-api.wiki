# API: MMAPI::ModSave::Write

> [[API Reference|API-Reference]] / [[MMAPI::ModSave|API-MMAPI-ModSave]]

Writes this mod's per-save JSON data.

## Syntax

```cpp
void Write(const std::string& save_prefix, const nlohmann::json& data);
```

## Parameters

#### save_prefix

The stable save identifier for the current save slot.

#### data

The JSON data to write.

## Usage

```cpp
nlohmann::json data;
data["unlocked"] = true;

MMAPI::ModSave::Write(save_prefix, data);
```

## Return Value

This function does not return a value.

## Notes

The file is written with 4-space indentation. Write failures are logged with [[MMAPI::Log::Error|API-MMAPI-Log-Error]].
