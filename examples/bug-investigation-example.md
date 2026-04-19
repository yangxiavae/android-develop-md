# Bug Investigation Example

## Incident Summary

- observed behavior:
  saved articles disappear after app relaunch in release builds
- expected behavior:
  saved articles should remain visible after restart
- affected users or flows:
  users relying on read-later behavior

## Environment

- app version:
  1.8.0
- build variant:
  release
- device / OS:
  Pixel 8 / Android 15
- network condition:
  offline and online both reproduce

## Reproduction

1. Open an article
2. Save it
3. Kill the app
4. Relaunch and open saved articles

## Likely Scope

- affected module:
  `:feature:saved`
- affected screen or feature:
  saved articles list
- related systems:
  local persistence, release configuration, schema migration

## Hypotheses

- hypothesis:
  release shrinking removed a persistence-related class or adapter
  evidence:
  debug works, release fails
  how to verify:
  inspect release logs, ProGuard rules, and persistence setup
- hypothesis:
  saved entity mapping fails on cold start only in release
  evidence:
  write succeeds before app kill, read fails after relaunch
  how to verify:
  trace DB read path on startup in release build

## Failure Shape

- crash:
  none reported
- silent bad state:
  yes, list appears empty even when data should exist
- stale data:
  possible
- release-only:
  yes
- race or timing:
  possible if persistence init is delayed

## Regression Risk

- nearby code paths:
  article detail, local cache restore, startup initialization
- data risk:
  high, saved data trust is part of core user expectation
- release risk:
  high, debug behavior hides the issue

## Recommended Fix Direction

- immediate fix:
  reproduce in release, inspect persistence init and shrink rules, verify cold-start read path
- follow-up fix:
  add release verification checklist for persistence-backed features

## Write-back Candidates

- new retro:
  yes, release-only persistence failure is reusable knowledge
- fact to update:
  release behavior around persistence setup
- rule to add or refine:
  release verification for local-data features
