# Persistence Baseline

## Type

fact

## Scope

cross-project

## Statement

Default Android persistence baseline:

- use structured local storage only when it supports a real product or sync need
- separate storage models from network DTOs and UI models when they evolve differently
- make cache ownership explicit, including who invalidates and who refreshes
- document whether local persistence is source of truth, cache, or temporary convenience

## Why It Matters

Local persistence turns from "helpful" to "mystery state" fast when ownership is not written down.

## Applies When

- introducing Room or local caches
- reviewing offline support
- debugging stale data

## Source

Android baseline default for reusable project setup

## Related

- `../rules/cache-ownership.md`
- `../rules/repository-boundary.md`

## Last Reviewed

2026-04-19
