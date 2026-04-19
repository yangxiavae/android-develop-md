# Android Development Guide

## Purpose

This is the shortest path to "how Android work gets done in this repo."

Use it as an onboarding bridge between architecture docs and granular rule cards.

## Start Here

When working on a new requirement:

1. Read the feature request.
2. Read [Module Map](./module-map.md).
3. Read relevant cards in `facts/` and `rules/`.
4. Check `retros/` for similar failures.
5. Check `decisions/` for prior tradeoffs.

## Minimum Implementation Checklist

- confirm target module
- confirm state management pattern
- confirm navigation impact
- confirm test minimum
- check if this introduces a new rule or decision
- check if any build variant behavior changes
- confirm network and error behavior if the feature is API-backed
- confirm mapping boundary if new DTO or entity shapes are introduced

## Minimum Review Checklist

- does the change respect module boundaries
- does state live in the right place
- does naming fit local conventions
- does the test plan match project expectations
- is there anything worth writing back
- does this accidentally couple UI code to data-source code
- are release-only and failure states explicitly accounted for

## Related

- [Architecture Overview](./architecture.md)
- [Module Map](./module-map.md)
- [Testing Minimum](../rules/testing-minimum.md)
