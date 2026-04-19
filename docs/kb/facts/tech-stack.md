# Tech Stack

## Type

fact

## Scope

project

## Statement

Default Android baseline stack for new project setup:

- Kotlin as the primary language
- Jetpack Compose for new UI work
- AndroidX Navigation or equivalent explicit navigation layer
- ViewModel plus Flow or StateFlow for screen state
- Coroutines for async work
- Repository pattern between UI-facing logic and data sources
- Room or equivalent local persistence when structured offline data is needed
- Retrofit plus OkHttp or equivalent for HTTP APIs
- Gradle Kotlin DSL for build configuration
- JUnit plus AndroidX test stack for automated tests

## Why It Matters

Agents need explicit stack facts to stop suggesting patterns the project does not use.

## Applies When

- proposing implementation plans
- reviewing libraries and patterns
- onboarding a new contributor or agent

## Source

Android baseline default for reusable project setup

## Related

- `build-variants.md`
- `../overview/architecture.md`

## Last Reviewed

2026-04-19
