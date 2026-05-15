# API: MMAPI::Status

Result code returned by MMAPI setup APIs, including module `Enable()` functions and hook registrars.

## Syntax

```cpp
enum class Status : int
{
    Success,
    InvalidParameter,
    NotInitialized,
    AlreadyRegistered,
    InstallFailed,
};

constexpr bool IsSuccess(Status status) noexcept;
constexpr const char* ToString(Status status) noexcept;
```

## Values

| Value | Usage |
| ----- | ----- |
| `MMAPI::Status::Success` | The operation completed successfully. |
| `MMAPI::Status::InvalidParameter` | A required argument was null or invalid. |
| `MMAPI::Status::NotInitialized` | `MMAPI::Initialize` has not been called correctly. |
| `MMAPI::Status::AlreadyRegistered` | A callback is already registered for that hook. |
| `MMAPI::Status::InstallFailed` | MMAPI could not install the underlying YYTK/Aurie hook. |

## Usage

```cpp
MMAPI::Status status = MMAPI::Player::Hooks::BeforeStaminaChange(OnStaminaChange);
if (!MMAPI::IsSuccess(status))
{
    MMAPI::Log::Error("BeforeStaminaChange failed: %s", MMAPI::ToString(status));
}
```

## Notes

`MMAPI::Status` is MMAPI's public status type. It keeps mod code from depending on Aurie status values for MMAPI-specific setup errors.
