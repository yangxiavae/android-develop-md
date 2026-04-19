# Architecture Review Example

## Change Summary

- what is changing:
  a proposal adds article bookmarking by writing directly from the screen to Room and also calling a remote API from the same ViewModel
- why:
  the author wanted a faster path to ship

## Architecture Fit

- fits current module map:
  partially
- conflicts with current architecture:
  yes, UI-facing code reaches into persistence and remote concerns directly

## Boundary Review

- module ownership:
  feature module ownership is fine, but data access belongs behind a repository boundary
- dependency direction:
  feature UI should not coordinate multiple data sources directly
- repository boundary:
  violated, remote and local coordination is happening in the ViewModel
- mapping boundary:
  DTO and entity shape risk leaking into UI state

## State and UI Review

- ViewModel ownership:
  screen state ownership is fine
- Compose local state:
  no obvious issue
- UI state contract:
  empty and offline states are not specified
- navigation arguments:
  proposal is clean if only article IDs are passed

## Failure and Release Review

- network failure handling:
  missing, bookmark sync failure is not modeled
- empty state handling:
  missing, saved list could render blank
- release-only risks:
  if bookmark sync depends on reflection-heavy serialization, release check is required

## Test Review

- current test coverage:
  proposal mentions only one happy-path repository test
- missing tests:
  ViewModel error state, offline behavior, and release smoke verification

## Findings

- severity:
  high
  issue:
  ViewModel is coordinating persistence and network directly
  recommendation:
  move bookmark coordination behind a repository boundary
- severity:
  medium
  issue:
  UI state contract ignores empty and offline cases
  recommendation:
  define explicit loading, success, empty, and error states before implementation

## Write-back Candidates

- outdated fact:
  none
- missing rule:
  none, existing repository boundary rule already covers this
- needed ADR:
  only if bookmark sync introduces a durable cross-layer pattern
- needed retro:
  add one if this anti-pattern already caused bugs elsewhere
