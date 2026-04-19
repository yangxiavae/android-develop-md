# android-bug-investigate

## Purpose

Investigate Android bugs using project memory first, then code inspection.

## Use When

- a crash needs root cause analysis
- a user flow regressed
- behavior differs across build variants or environments

## Read First

1. relevant cards in `docs/kb/facts/`
2. relevant cards in `docs/kb/retros/`
3. relevant cards in `docs/kb/rules/`
4. any decision that explains the affected subsystem

## Inputs

- logs
- repro steps
- affected build variant
- affected module or flow

## Workflow

1. Restate the observed behavior.
2. Name likely modules.
3. Search similar retros.
4. Check environment and build assumptions.
5. Form root cause hypotheses.
6. Define validation steps.
7. Define regression risks.
8. Produce a retro write-back recommendation.

## Output Format

Use `templates/bug-investigation-template.md`.

Required sections:

- observed issue
- likely scope
- hypotheses
- validation steps
- regression risks
- write-back candidates

## Write-back Check

Before closing, ask:

- should a new retro be added
- should a fact card be updated
- should a new rule exist because this bug was avoidable
