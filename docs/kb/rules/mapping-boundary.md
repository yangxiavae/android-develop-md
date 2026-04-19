# Mapping Boundary

## Type

rule

## Scope

cross-project

## Statement

Map external or storage-facing models into domain or UI-facing models at a clear boundary. Do not let DTO shape leak upward through the app just because it is convenient.

## Why It Matters

If transport shape becomes app shape, small API changes spread through the entire codebase.

## Applies When

- adding a new endpoint
- introducing persistence entities
- reviewing model reuse across layers

## Source

Android baseline default for reusable project setup

## Related

- `repository-boundary.md`
- `../facts/networking-baseline.md`

## Last Reviewed

2026-04-19
