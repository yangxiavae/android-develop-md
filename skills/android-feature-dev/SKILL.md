# android-feature-dev

## Purpose

Implement a requirement using project knowledge instead of generic Android assumptions.

## Use When

- a feature request needs an implementation plan
- an agent is about to code a new requirement
- a feature needs explicit module, state, and test decisions

## Read First

1. `docs/kb/overview/module-map.md`
2. `docs/kb/overview/android-development-guide.md`
3. relevant cards in `docs/kb/facts/`
4. relevant cards in `docs/kb/rules/`
5. similar entries in `docs/kb/retros/`

## Inputs

- requirement statement
- affected screen or flow
- expected user outcome

## Workflow

1. Restate the feature in user terms.
2. Identify impacted modules.
3. Identify navigation impact.
4. Identify state ownership.
5. Identify data dependencies.
6. Identify test minimum.
7. Identify known risks from prior retros.
8. Produce a write-back recommendation.

## Output Format

Use `templates/feature-plan-template.md`.

Required sections:

- user outcome
- scope
- impacted modules
- UI and navigation impact
- state plan
- data plan
- variant and release impact
- risks
- test checklist
- write-back candidates

## Write-back Check

Before closing, ask:

- did this feature reveal a new project fact
- did this feature require a new rule
- did this feature expose a new pitfall
- did this feature create a decision worth recording
