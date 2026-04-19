# List Performance

## Type

rule

## Scope

cross-project

## Statement

Any scrollable list with non-trivial content should define item identity, image loading behavior, paging or batching strategy, and empty / error / loading states before it is considered done.

## Why It Matters

List screens are where Android apps quietly become janky.

## Applies When

- building feeds
- building search results
- reviewing long or dynamic lists

## Source

Android baseline default for reusable project setup

## Related

- `ui-state-contract.md`
- `../facts/performance-baseline.md`

## Last Reviewed

2026-04-19
