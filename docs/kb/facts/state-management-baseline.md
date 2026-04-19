# State Management Baseline

## Type

fact

## Scope

cross-project

## Statement

Default Android state-management baseline:

- screen state lives in a ViewModel or equivalent screen-level state holder
- long-lived async streams are exposed as Flow or StateFlow
- one-off UI events are modeled explicitly, not hidden in mutable flags
- Compose local state is reserved for ephemeral UI concerns

## Why It Matters

State ownership confusion is one of the fastest ways for Android agents to generate fragile code.

## Applies When

- designing a new screen
- refactoring screen state
- reviewing event handling and loading logic

## Source

Android baseline default for reusable project setup

## Related

- `../rules/compose-state-rules.md`
- `../rules/viewmodel-boundary.md`

## Last Reviewed

2026-04-19
