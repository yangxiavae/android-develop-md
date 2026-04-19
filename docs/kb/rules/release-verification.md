# Release Verification

## Type

rule

## Scope

cross-project

## Statement

Every release candidate should define a minimum verification checklist: install, launch, auth if applicable, one core happy path, one failure path, and one rollback path.

## Why It Matters

Release confidence is not the same thing as "the build succeeded."

## Applies When

- preparing a release
- reviewing release process
- shipping risky changes

## Source

Android baseline default for reusable project setup

## Related

- `../facts/release-baseline.md`
- `testing-minimum.md`

## Last Reviewed

2026-04-19
