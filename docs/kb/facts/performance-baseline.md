# Performance Baseline

## Type

fact

## Scope

cross-project

## Statement

Default Android performance baseline:

- startup, scrolling, and perceived responsiveness are first-class product behavior
- heavy work should not run on the main thread
- list rendering and image loading need explicit care before scale exposes them
- Baseline Profiles should be considered for apps where startup and navigation speed matter

## Why It Matters

Performance regressions accumulate silently until the app feels cheap.

## Applies When

- adding expensive startup work
- building lists and feeds
- reviewing image-heavy or network-heavy screens

## Source

Android baseline default for reusable project setup

## Related

- `../rules/startup-budget.md`
- `../rules/list-performance.md`

## Last Reviewed

2026-04-19
