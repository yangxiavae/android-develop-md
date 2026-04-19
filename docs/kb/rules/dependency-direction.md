# Dependency Direction

## Type

rule

## Scope

project

## Statement

Any new dependency between Android modules must be justified against the intended architecture before code is added.

## Why It Matters

Bad dependency edges are cheap to create and expensive to unwind.

## Applies When

- adding a module dependency
- moving shared code
- reviewing architecture changes

## Source

Initial repository rule

## Related

- `../overview/module-map.md`
- `../decisions/adr-000-template.md`

## Last Reviewed

2026-04-19
