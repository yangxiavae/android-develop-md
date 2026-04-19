# Compose State Rules

## Type

rule

## Scope

project

## Statement

New Compose work must explicitly state which state is screen state, which state is ephemeral UI state, and where each one lives.

## Why It Matters

Android UI code rots fast when state ownership is implied instead of stated.

## Applies When

- building a new screen
- refactoring a Compose flow
- reviewing ViewModel and UI ownership

## Source

Initial repository rule, derived from the design goal to make agent decisions explicit

## Related

- `viewmodel-boundary.md`
- `../overview/architecture.md`

## Last Reviewed

2026-04-19
