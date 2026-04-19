# Module Map

## Purpose

Describe what each module owns and who may depend on it.

This file should help an agent answer:

- where a feature belongs
- which module is safe to edit
- what dependencies are allowed

## Current Status

Project module structure has not been documented yet.

Until a real module list exists, use this baseline split:

- `:app` for application shell and high-level wiring
- `:feature:*` modules for user-facing vertical features
- `:core:ui` for reusable design-system components
- `:core:model` for shared models that are stable across features
- `:core:data` for repository implementations and shared data access
- `:core:common` for low-level utilities only if the code is genuinely shared

## Suggested Table

| Module | Responsibility | Depends On | Used By | Notes |
|--------|----------------|------------|---------|-------|
| `:app` | entry point | TBD | user-facing app | fill in |

## Dependency Direction

Capture the allowed rules here, then link each rule card.

Examples:

- feature modules cannot depend on sibling feature modules directly
- UI modules cannot talk to remote data sources directly
- shared UI stays separate from feature state logic
- app shell wires feature entry points, it should not absorb feature business logic

## Related

- [Architecture Overview](./architecture.md)
- [Dependency Direction Rule](../rules/dependency-direction.md)
