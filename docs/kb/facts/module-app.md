# App Module

## Type

fact

## Scope

project

## Statement

The `:app` module is expected to remain the application entry point and integration shell until a more detailed module map is documented.

## Why It Matters

Agents need one stable anchor for startup flow, manifest ownership, and app-level wiring.

## Applies When

- tracing app launch
- locating the main entry point
- deciding whether code belongs in `:app` or a feature module

## Source

Project bootstrap assumption, pending concrete module inventory

## Related

- `../overview/module-map.md`
- `../overview/architecture.md`

## Last Reviewed

2026-04-19
