# API: MMAPI::Mail::Exists

> [[API Reference|API-Reference]] / [[MMAPI::Mail|API-MMAPI-Mail]]

Checks whether Ari's inbox contains a mail entry.

## Syntax

```cpp
bool Exists(std::string mail_name);
```

## Parameters

#### mail_name

The internal mail name to check.

## Usage

```cpp
bool already_sent = MMAPI::Mail::Exists("my_mod_intro_letter");
```

## Return Value

Returns `true` if the mail exists in Ari's inbox. Returns `false` otherwise.
