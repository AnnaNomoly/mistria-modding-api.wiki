# API: MMAPI::Dates::BeforeRunDateContext

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Context passed to [[MMAPI::Dates::Hooks::BeforeRunDate|API-MMAPI-Dates-Hooks-BeforeRunDate]].

## Methods

| Method | Description |
| ------ | ----------- |
| `int GetDateId() const` | Returns the raw date id. |
| `MMAPI::Dates::Ids GetDate() const` | Returns the date enum value. |
| `bool HasNpc() const` | Returns whether an NPC argument was present. |
| `int GetNpcId() const` | Returns the raw NPC id, or `-1` if absent. |
| `MMAPI::NPC::Ids GetNpc() const` | Returns the NPC enum value. |
