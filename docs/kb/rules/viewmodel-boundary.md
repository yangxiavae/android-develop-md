# ViewModel Boundary

## Type

rule

## Scope

project

## Statement

A ViewModel should own screen-level state and orchestration, not raw UI rendering concerns and not direct framework-heavy view logic.

## Why It Matters

When ViewModel boundaries are fuzzy, Android code gets harder to test and easier to couple to the wrong layer.

## Applies When

- introducing a new ViewModel
- moving state between UI and ViewModel
- reviewing feature architecture

## Source

Initial repository rule, pending project-specific refinement

## Related

- `compose-state-rules.md`
- `testing-minimum.md`

## Last Reviewed

2026-04-19
