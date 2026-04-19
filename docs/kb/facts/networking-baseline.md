# Networking Baseline

## Type

fact

## Scope

cross-project

## Statement

Default Android networking baseline:

- use one clear HTTP client stack per app
- centralize base URL, headers, auth wiring, and timeouts
- keep API DTOs separate from UI models when shapes diverge
- define retry expectations explicitly, not by accident
- treat offline, timeout, and server-error behavior as product behavior, not transport trivia

## Why It Matters

Agents often wire network calls too close to UI code and ignore failure semantics until late.

## Applies When

- adding a new API
- changing auth headers
- reviewing repository or remote data source code

## Source

Android baseline default for reusable project setup

## Related

- `../rules/network-error-contract.md`
- `../rules/repository-boundary.md`

## Last Reviewed

2026-04-19
