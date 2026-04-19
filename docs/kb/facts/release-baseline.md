# Release Baseline

## Type

fact

## Scope

cross-project

## Statement

Default Android release baseline:

- release behavior must be treated as distinct from debug behavior
- obfuscation, shrinking, signing, and logging differences must be documented
- every release should have a verification path for install, launch, core flow, and rollback readiness

## Why It Matters

Android apps often fail in release for reasons that never appear in local debug builds.

## Applies When

- preparing a release
- adding reflection-heavy libraries
- debugging release-only issues

## Source

Android baseline default for reusable project setup

## Related

- `build-variants.md`
- `../rules/release-verification.md`

## Last Reviewed

2026-04-19
