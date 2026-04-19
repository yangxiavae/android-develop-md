# Android Skill and Knowledge Base Template

This repository is a template for building an AI-first Android project memory system.

It is designed to help an agent:

- implement features with project-aware context,
- review architecture against written rules,
- onboard quickly into a module or feature area,
- investigate bugs using prior facts, decisions, and retros.

## What Is In Here

- [DESIGN.md](./DESIGN.md): the operating model and system definition
- [docs/kb/](./docs/kb/README.md): the knowledge base
- [skills/](./skills): task-oriented Android skills
- [templates/](./templates/README.md): consistent output shapes
- [examples/](./examples/README.md): examples of good outputs

## Core Model

This template separates concerns cleanly:

- knowledge base = project memory
- skills = task workflow
- templates = output structure
- examples = calibration only

## How To Use This Template

### 1. Start with the knowledge base

Read:

1. [docs/kb/README.md](./docs/kb/README.md)
2. [docs/kb/overview/architecture.md](./docs/kb/overview/architecture.md)
3. [docs/kb/overview/module-map.md](./docs/kb/overview/module-map.md)
4. [docs/kb/overview/android-development-guide.md](./docs/kb/overview/android-development-guide.md)

### 2. Replace baseline facts with project truth

The repository ships with Android baseline cards. For a real project:

- keep reusable baseline rules that still apply
- replace generic facts with real module, stack, and release information
- add project-specific retros and decisions as work happens

### 3. Use the skills

Available v1 skills:

- [android-feature-dev](./skills/android-feature-dev/SKILL.md)
- [android-arch-review](./skills/android-arch-review/SKILL.md)
- [android-onboarding](./skills/android-onboarding/SKILL.md)
- [android-bug-investigate](./skills/android-bug-investigate/SKILL.md)

### 4. Use templates for output consistency

Do not improvise structure when the output needs to be reviewed or written back.

Start with:

- [feature-plan-template](./templates/feature-plan-template.md)
- [arch-review-template](./templates/arch-review-template.md)
- [bug-investigation-template](./templates/bug-investigation-template.md)
- [onboarding-template](./templates/onboarding-template.md)

### 5. Use examples carefully

Examples are not facts.

Read [examples/README.md](./examples/README.md) before using any example output. `docs/kb/` always wins over `examples/`.

## Suggested Adoption Path

For a real Android project:

1. copy this template into the repo or adapt its structure
2. replace `facts/` with real project facts first
3. keep `rules/` as baseline guardrails, then refine them
4. start using one skill on one real task
5. write back what you learn

## First Good Next Step

Take one real Android feature and run it through:

- `docs/kb/`
- `skills/android-feature-dev/SKILL.md`
- `templates/feature-plan-template.md`

That is the fastest way to turn this from a template into a working system.
