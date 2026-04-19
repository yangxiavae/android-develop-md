# Repository Boundary

## Type

rule

## Scope

cross-project

## Statement

Repositories own coordination between local data, remote data, caching, and mapping. UI and ViewModel code should depend on repository-facing abstractions, not raw data sources.

## Why It Matters

If UI code reaches through to network or database layers directly, the project loses its boundaries almost immediately.

## Applies When

- introducing a new data flow
- adding a remote call
- reviewing architectural coupling

## Source

Android baseline default for reusable project setup

## Related

- `dependency-direction.md`
- `viewmodel-boundary.md`

## Last Reviewed

2026-04-19
