# API: MMAPI::Crafting::Hooks::BeforePayComponentCosts

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Registers a callback that runs before the game's `pay_component_costs` script, the step that deducts crafting materials from inventory. Call `ctx.Cancel()` to skip the deduction (the craft still proceeds, but materials aren't consumed).

## Syntax

```cpp
MMAPI::Status BeforePayComponentCosts(
    void(*callback)(MMAPI::Crafting::BeforePayComponentCostsContext&)
);
```

## Context

The callback receives [[MMAPI::Crafting::BeforePayComponentCostsContext|API-MMAPI-Crafting-BeforePayComponentCostsContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.Cancel()` | Prevents the material deduction script from running for this craft. |

## Usage

```cpp
MMAPI::Crafting::Hooks::BeforePayComponentCosts(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Crafting::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Crafting::BeforePayComponentCostsContext|API-MMAPI-Crafting-BeforePayComponentCostsContext]] reference.
