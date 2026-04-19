# Build Variants

## Type

fact

## Scope

project

## Statement

Default build-context baseline:

- keep `debug` and `release` behavior differences explicit
- use product flavors only when there is a real environment or distribution need
- never hide environment-specific behavior inside scattered constants
- record signing, API endpoints, feature flags, and logging differences by variant

## Why It Matters

Many Android bugs are variant-specific. If the project does not encode build context, agents guess.

## Applies When

- adding flavor-dependent code
- wiring environment config
- debugging "works on debug, fails on release"

## Source

Android baseline default for reusable project setup

## Related

- `tech-stack.md`
- `../retros/README.md`

## Last Reviewed

2026-04-19
