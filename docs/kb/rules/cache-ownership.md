# Cache Ownership

## Type

rule

## Scope

cross-project

## Statement

If a feature caches data, the project must define who owns cache refresh, who invalidates stale entries, and what the user sees while stale data is present.

## Why It Matters

Caching bugs look like random product flakiness unless ownership is explicit.

## Applies When

- adding local persistence
- introducing memoized or cached data paths
- reviewing stale data bugs

## Source

Android baseline default for reusable project setup

## Related

- `repository-boundary.md`
- `../facts/persistence-baseline.md`

## Last Reviewed

2026-04-19
