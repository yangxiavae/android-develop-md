# android-arch-review

## Purpose

Review a proposal or diff against the project's Android architecture, not just generic best practices.

## Use When

- reviewing a design
- reviewing a PR
- checking module boundaries or state management choices

## Read First

1. `docs/kb/overview/architecture.md`
2. `docs/kb/overview/module-map.md`
3. `docs/kb/rules/dependency-direction.md`
4. `docs/kb/rules/compose-state-rules.md`
5. related entries in `docs/kb/decisions/` and `docs/kb/retros/`

## Inputs

- plan, diff, or description of change

## Workflow

1. Restate the change.
2. Check module ownership.
3. Check dependency direction.
4. Check state ownership.
5. Check testing minimum.
6. Check whether prior decisions are being violated.
7. Identify missing documentation or write-back.

## Output Format

Use `templates/arch-review-template.md`.

Required sections:

- architecture fit
- boundary issues
- state-management issues
- test gaps
- decision conflicts
- recommendation

## Write-back Check

Before closing, ask:

- did this review reveal a missing rule
- did this review reveal an outdated fact
- did this review produce a reusable architecture decision
