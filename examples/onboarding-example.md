# Onboarding Example

## Scope

- project or module:
  `:feature:saved`

## One-Paragraph Summary

- This module owns the read-later experience. It shows saved article summaries, reacts to local persistence updates, and sends users onward to article detail. It should not own article fetching for the entire app or broad navigation wiring outside its feature boundary.

## What This Area Owns

- saved articles list screen
- feature-level ViewModel and UI state
- interactions with saved-article repository abstractions

## What It Should Not Own

- direct Room implementation details
- app-wide navigation shell decisions
- raw network coordination logic

## Key Entry Points

- file or module:
  `SavedArticlesRoute`
  why it matters:
  entry point for the feature screen and navigation hook
- file or module:
  `SavedArticlesViewModel`
  why it matters:
  central owner of screen state and async orchestration
- file or module:
  `SavedArticlesRepository`
  why it matters:
  boundary for persistence and future sync behavior

## Critical Rules

- use explicit UI state contract
- keep storage access behind repository boundary
- pass only stable IDs through navigation

## Known Pitfalls

- mixing transient UI state with persisted screen state
- blank screen instead of explicit empty state
- release-only persistence issues hidden by debug success

## Decisions That Matter

- saved articles are local-first in v1
- feature module owns screen logic, not persistence details

## Recommended Reading Order

1. architecture overview
2. module map
3. saved feature route and ViewModel
4. repository boundary rules
5. saved feature retros and decisions

## Write-back Candidates

- missing fact:
  record exact module path and entry files once project code exists
- outdated map:
  update module map if saved feature becomes shared across app surfaces
- missing glossary item:
  define "local-first" if that becomes a common project term
