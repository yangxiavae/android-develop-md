# Navigation Structure

## Type

fact

## Scope

project

## Statement

Default navigation baseline:

- define navigation ownership at the feature or app-shell level
- keep route names explicit and stable
- pass only small, stable identifiers through navigation arguments
- resolve heavy objects from repositories or state holders after navigation
- document deep links separately from internal route names when both exist

## Why It Matters

Navigation errors spread fast. Agents make bad edits when they cannot see route ownership.

## Applies When

- adding a screen
- changing route arguments
- wiring deep links

## Source

Android baseline default for reusable project setup

## Related

- `../rules/compose-state-rules.md`
- `../decisions/README.md`

## Last Reviewed

2026-04-19
