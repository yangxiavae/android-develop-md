# App Module

## Type

fact

## Scope

cross-project

## Statement

In app-based Android projects, the `:app` module usually acts as the application entry point and integration shell until a project-specific module map says otherwise.

## Why It Matters

Agents need one stable anchor for startup flow, manifest ownership, and app-level wiring.

## Applies When

- tracing app launch
- locating the main entry point
- deciding whether code belongs in `:app` or a feature module

## Source

Android baseline default for reusable project setup, pending concrete module inventory

## Related

- `../overview/module-map.md`
- `../overview/architecture.md`

## Last Reviewed

2026-04-19
