# DI Scope Policy

## Type

rule

## Scope

cross-project

## Statement

Dependency scope must match real ownership. App-wide singletons are for true app-wide concerns, not just for convenience. Feature and screen dependencies should be scoped closer when possible.

## Why It Matters

Over-scoped dependencies create hidden state, hard-to-reproduce bugs, and test pain.

## Applies When

- introducing new DI bindings
- reviewing singleton usage
- debugging state leakage across screens or sessions

## Source

Android baseline default for reusable project setup

## Related

- `../facts/dependency-injection-baseline.md`
- `dependency-direction.md`

## Last Reviewed

2026-04-19
