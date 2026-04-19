# Network Error Contract

## Type

rule

## Scope

cross-project

## Statement

Every network-backed feature must define what the user sees for timeout, offline, unauthorized, empty-success, and server-error cases. Do not collapse them into one generic failure state.

## Why It Matters

The happy path is cheap. Reliable Android UX comes from handling the five failure shapes users actually hit.

## Applies When

- designing API-backed screens
- reviewing retry behavior
- defining UI state models

## Source

Android baseline default for reusable project setup

## Related

- `ui-state-contract.md`
- `../facts/networking-baseline.md`

## Last Reviewed

2026-04-19
