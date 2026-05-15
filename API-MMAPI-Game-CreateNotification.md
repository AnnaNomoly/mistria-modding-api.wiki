# API: MMAPI::Game::CreateNotification

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Displays a localized notification popup.

## Syntax

```cpp
void CreateNotification(bool ignore_cooldown, const std::string& notification_key);
```

## Parameters

`ignore_cooldown`
: When `true`, bypasses the 5-second per-key cooldown and always displays the notification.

`notification_key`
: The localization string key for the notification text.

## Usage

```cpp
MMAPI::Game::CreateNotification(false, "Notifications/Mods/MyMod/welcome");
```

## Return Value

This function does not return a value.
