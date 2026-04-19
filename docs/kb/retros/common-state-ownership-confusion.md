# Retro: Common State Ownership Confusion

## Date

2026-04-19

## Scope

cross-project

## What Happened

A screen became fragile because loading state, transient UI state, and persisted screen state were mixed together without clear ownership.

## Why It Happened

The project did not state which state belonged in Compose local state and which belonged in a ViewModel or screen state holder.

## Fix

Define state ownership explicitly before implementation and review screens against that contract.

## Prevention

- keep `facts/state-management-baseline.md` current
- enforce `rules/compose-state-rules.md`
- enforce `rules/ui-state-contract.md`

## Related

- facts: `../facts/state-management-baseline.md`
- rules: `../rules/compose-state-rules.md`, `../rules/ui-state-contract.md`
- decisions:

## Last Reviewed

2026-04-19
