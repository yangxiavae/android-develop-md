# ADR-002: Error and Release Awareness Are First-Class

## Status

accepted

## Context

Android features often look complete in debug happy paths but fail under real network errors or release-only conditions.

## Decision

Treat network failure modes and release verification as part of normal feature design, not polish.

## Consequences

What gets better:

- fewer "works on my machine" Android changes
- clearer requirements for feature and review skills

What gets worse:

- slightly more upfront checklist work

What follow-up work does this create:

- features must name failure states explicitly
- release validation must be written down

## Related

- facts: `../facts/networking-baseline.md`, `../facts/release-baseline.md`
- rules: `../rules/network-error-contract.md`, `../rules/release-verification.md`
- retros: `../retros/common-release-only-failure.md`

## Last Reviewed

2026-04-19
