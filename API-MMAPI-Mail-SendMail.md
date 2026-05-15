# API: MMAPI::Mail::SendMail

Namespace: [[MMAPI::Mail|API-MMAPI-Mail]]

Adds mail to Ari's inbox.

## Syntax

```cpp
void SendMail(std::string mail_name);
```

## Parameters

#### mail_name

The internal mail name to add.

## Usage

```cpp
if (!MMAPI::Mail::Exists("my_mod_intro_letter"))
{
    MMAPI::Mail::SendMail("my_mod_intro_letter");
}
```

## Return Value

This function does not return a value.
