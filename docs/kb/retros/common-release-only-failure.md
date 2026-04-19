# Retro: Common Release-Only Failure

## Date

2026-04-19

## Scope

cross-project

## What Happened

The app worked in debug but failed in release because release-only behavior was not treated as a separate runtime condition.

## Why It Happened

Shrinking, obfuscation, signing, logging, reflection, or environment differences were never tested as first-class release concerns.

## Fix

Add a release verification checklist and record release-specific assumptions in the knowledge base.

## Prevention

- keep `facts/release-baseline.md` current
- enforce `rules/release-verification.md`
- add targeted release smoke validation before shipping

## Related

- facts: `../facts/release-baseline.md`, `../facts/build-variants.md`
- rules: `../rules/release-verification.md`
- decisions:

## Last Reviewed

2026-04-19
