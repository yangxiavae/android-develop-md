# ADR-001: Baseline Android Architecture

## Status

accepted

## Context

This repository needs a default Android architecture stance before any project-specific facts are added.

## Decision

Use a layered Android baseline:

- Compose for new UI
- ViewModel for screen state
- repositories as data boundary
- explicit navigation ownership
- tests defined per change, not left implicit

## Consequences

What gets better:

- agents have a stable default operating model
- architecture reviews can reference written expectations

What gets worse:

- future projects that intentionally diverge must record that divergence

What follow-up work does this create:

- replace generic defaults with project-specific facts when a real app is added

## Related

- facts: `../facts/tech-stack.md`, `../facts/state-management-baseline.md`
- rules: `../rules/repository-boundary.md`, `../rules/ui-state-contract.md`
- retros:

## Last Reviewed

2026-04-19
