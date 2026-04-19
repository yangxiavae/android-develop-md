# WorkManager Usage

## Type

rule

## Scope

cross-project

## Statement

Use WorkManager only for deferrable work that must survive app restarts or process death. Do not use it as a default wrapper for ordinary in-screen async work.

## Why It Matters

Android projects get weird fast when background work tools are used for the wrong job.

## Applies When

- adding sync jobs
- adding uploads or retries
- reviewing background execution plans

## Source

Android baseline default for reusable project setup

## Related

- `repository-boundary.md`
- `testing-minimum.md`

## Last Reviewed

2026-04-19
