# Architecture Overview

## Purpose

Describe the project's current Android architecture in one place.

This file is the top-level map. It should not carry every detail. It should point to detail cards.

## Current Status

This repository does not yet describe one concrete app. Until a project-specific version replaces this file, use the baseline below.

## Baseline Architecture

### Recommended Layering

- UI layer for screens, composables, UI state rendering, and navigation triggers
- domain layer only when use cases meaningfully simplify reuse or orchestration
- data layer for repositories, network data sources, local data sources, and mappers

### Dependency Direction

- UI depends on domain or data-facing abstractions
- domain depends on repository abstractions, not framework UI code
- data depends on platform and library integrations
- lower layers never depend on feature UI modules

### State Management Baseline

- ViewModel owns screen state and async orchestration
- Compose local state owns ephemeral UI-only concerns, for example expansion, focus, and transient input polish
- repositories expose data streams or suspend APIs, not UI models tied to framework code

### Background Work Strategy

- use WorkManager for deferrable and persistent background tasks
- use in-process coroutines for work scoped to an active screen or feature
- make retry and idempotency expectations explicit before adding background jobs

## Expected Sections

### Layering

Document the active layers, for example:

- UI layer
- domain layer, if used
- data layer
- infra / platform layer

### State Management

Document:

- where screen state lives
- what belongs in ViewModel
- what stays local to Compose UI

### Navigation

Link to:

- `../facts/navigation-structure.md`
- related ADRs in `../decisions/`

### Data Boundaries

Document:

- repositories
- data sources
- caching strategy
- API boundary rules

Baseline rule:

- repositories are the only layer that coordinate multiple data sources
- composables should not call network or database code directly

### Build and Runtime Context

Link to:

- `../facts/build-variants.md`
- `../facts/tech-stack.md`

## Related

- [Module Map](./module-map.md)
- [Android Development Guide](./android-development-guide.md)
