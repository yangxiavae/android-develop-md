# Android Project Knowledge Base

This directory is the project memory layer for Android development work.

It is designed for AI / Agent consumption first, then human reuse.

## Structure

- `overview/` high-level maps of the project
- `facts/` project reality, what exists right now
- `rules/` team constraints, what new work must follow
- `retros/` lessons from bugs, incidents, and failed approaches
- `decisions/` rationale for important design choices

## Reading Order

For a new agent or newcomer:

1. `overview/architecture.md`
2. `overview/module-map.md`
3. `overview/android-development-guide.md`
4. relevant cards in `facts/` and `rules/`
5. related entries in `retros/` and `decisions/`

## Retrieval Priority

When an agent is gathering context, use this order:

1. `docs/kb/` for truth about the project or the Android baseline
2. `templates/` for required output structure
3. `examples/` for reference quality only

Examples must never override facts.

## Baseline vs Project-Specific

This repository currently ships with Android baseline cards so the system is usable before one concrete app is documented.

Rule of thumb:

- if a card describes broad Android defaults, mark it as `cross-project`
- if a card describes the real app in front of you, mark it as `project`, `module`, or `feature`

Project-specific truth should replace generic defaults when the two disagree.

## Operating Rule

Every meaningful task should end with a write-back check:

- Did we learn a new fact?
- Did we refine a rule?
- Did we hit a new pitfall?
- Did we make a decision worth preserving?

If yes, update this knowledge base.
