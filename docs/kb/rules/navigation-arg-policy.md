# Navigation Argument Policy

## Type

rule

## Scope

cross-project

## Statement

Pass identifiers, enum-like values, and other small stable inputs through navigation. Do not pass large mutable objects or repository payloads as route arguments.

## Why It Matters

Route arguments should be stable across recomposition, process death, and future route changes. Passing heavy objects makes navigation brittle.

## Applies When

- adding a destination
- changing route parameters
- wiring deep links

## Source

Android baseline default for reusable project setup

## Related

- `../facts/navigation-structure.md`
- `compose-state-rules.md`

## Last Reviewed

2026-04-19
