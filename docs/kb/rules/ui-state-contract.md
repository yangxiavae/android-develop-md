# UI State Contract

## Type

rule

## Scope

cross-project

## Statement

Every meaningful screen should define how it represents loading, success, empty, and error states. Do not leave those states implicit.

## Why It Matters

Agents often implement only the happy path unless the state contract is written down.

## Applies When

- designing a new screen
- reviewing UI completeness
- defining screen-level state models

## Source

Android baseline default for reusable project setup

## Related

- `compose-state-rules.md`
- `../facts/state-management-baseline.md`

## Last Reviewed

2026-04-19
