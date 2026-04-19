# Dependency Injection Baseline

## Type

fact

## Scope

cross-project

## Statement

Default dependency injection baseline:

- keep construction and wiring explicit at module boundaries
- use one DI approach consistently within a project
- scope dependencies to the smallest lifetime that matches the real ownership model
- avoid turning DI containers into hidden service locators

## Why It Matters

DI improves structure only when ownership is obvious. Otherwise it just hides coupling behind annotations and generated code.

## Applies When

- adding a new dependency
- introducing or changing DI modules
- reviewing lifetime and scope issues

## Source

Android baseline default for reusable project setup

## Related

- `../rules/di-scope-policy.md`
- `../rules/dependency-direction.md`

## Last Reviewed

2026-04-19
