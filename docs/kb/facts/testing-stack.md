# Testing Stack

## Type

fact

## Scope

cross-project

## Statement

Default Android testing baseline:

- JUnit for unit tests
- coroutine test utilities for async logic
- AndroidX test stack for instrumented tests when device behavior matters
- Compose UI testing for critical screen flows
- fake repositories or test doubles at the repository boundary

## Why It Matters

Agents need to know which testing tools are normal before they invent one-off test styles.

## Applies When

- planning test coverage
- reviewing test gaps
- bootstrapping a new module

## Source

Android baseline default for reusable project setup

## Related

- `../rules/testing-minimum.md`
- `../overview/android-development-guide.md`

## Last Reviewed

2026-04-19
