# Design: Android Skill and Knowledge Base Foundation

Generated on 2026-04-19
Project: android-develop-md
Status: DRAFT
Mode: Builder / Methodology

## Problem Statement

We need a clear definition for two things that are easy to blur together:

1. What an Android project knowledge base is.
2. What an Android development skill is.

The goal is not to build a generic Android wiki. The goal is to build an AI-first project foundation so an agent can reliably:

- implement requirements,
- review architecture,
- explain the project to newcomers,
- investigate bugs.

The priority order is:

1. Requirement implementation
2. Architecture / review
3. Onboarding
4. Bug investigation

## What Makes This Cool

The interesting part is not "documents exist." That is table stakes.

The interesting part is that project memory becomes executable:

- the knowledge base stores project facts, rules, and lessons,
- the skill reads them as constraints and inputs,
- the skill produces output,
- the output gets written back as new project memory.

That turns scattered tribal knowledge into a working loop.

## Constraints

- AI / Agent is the first consumer, not the last.
- Human readability still matters, but it is secondary to machine usability.
- The system must support both project-specific facts and reusable Android practices.
- The system must stay maintainable. Skill logic and knowledge content cannot be fused into one giant prompt.
- The first version should optimize for usefulness, not platform complexity.

## Premises

1. A knowledge base should store project memory, not generic Android tutorials.
2. A skill should define task workflow, not be the primary container for long-form knowledge.
3. The best structure is two-layer on both sides:
   - task skills on top, reusable knowledge cards below
   - overview docs on top, granular cards below
4. The system should be designed around AI consumption first, then human reuse.
5. Every important task should have a write-back step, or the knowledge base will decay.

## Approaches Considered

### Approach A: Documentation-first repository

Summary:
Build a structured Android docs repository first. Treat skill behavior as a later add-on.

Effort: S
Risk: Medium

Pros:

- Fastest to start
- Easy for humans to understand
- Good first step for organizing project context

Cons:

- AI consumption stays weak
- Knowledge turns stale unless tied to execution
- No built-in task loop

Reuses:

- Existing markdown documentation habits

### Approach B: Skill-first prompt system

Summary:
Define task skills first and let them carry the knowledge inline in prompts and templates.

Effort: S
Risk: High

Pros:

- Fastest path to visible AI behavior
- Easy to prototype
- Useful before docs are complete

Cons:

- Prompts bloat quickly
- Knowledge duplication becomes a mess
- Hard to maintain consistency across skills

Reuses:

- Existing agent prompt patterns

### Approach C: AI-first knowledge base + task skills

Summary:
Define a structured knowledge base as project memory, then define skills as workflows that read from and write back to that memory.

Effort: M
Risk: Low

Pros:

- Clean separation of concerns
- Scales across tasks and projects
- Supports AI, humans, and teams with the same source of truth
- Makes project learning compound over time

Cons:

- Slightly more upfront design work
- Requires discipline around write-back

Reuses:

- Repo docs
- Existing project facts
- Existing architecture decisions
- Existing bug history and retros

## Recommended Approach

Choose Approach C.

This is the smallest design that stays clean under growth. It matches the real goal: not "have docs," but "make project memory executable."

## Core Definitions

### Definition: Knowledge Base

The Android project knowledge base is an AI-first, structured memory system that stores:

- project facts,
- team constraints,
- historical lessons,
- decision context.

It answers four questions:

- What does this project look like right now?
- What is allowed or forbidden here?
- What has gone wrong before?
- Why was this design chosen?

It is not:

- a generic Android tutorial site,
- a dump of links,
- a loose pile of notes.

### Definition: Skill

An Android development skill is a task-specific execution protocol for an AI agent.

It defines:

- what knowledge to read,
- how to reason through the task,
- what output to produce,
- what new information must be written back.

It is not:

- the long-term storage layer for project knowledge,
- a bag of static Android tips,
- a replacement for the knowledge base.

## Information Architecture

The system uses a dual two-layer model.

### Knowledge Base Layers

#### Layer 1: Overview Documents

High-level maps for humans and agents.

Examples:

- `architecture.md`
- `module-map.md`
- `android-development-guide.md`

Purpose:

- establish global context,
- explain project shape,
- direct readers to deeper cards.

#### Layer 2: Knowledge Cards

Small, targeted units that are easy for an agent to retrieve and cite.

Card families:

- `facts/`
- `rules/`
- `retros/`
- `decisions/`

Purpose:

- give precise constraints,
- avoid giant docs,
- support direct skill references.

### Skill Layers

#### Layer 1: Task Skills

Examples:

- `android-feature-dev`
- `android-arch-review`
- `android-onboarding`
- `android-bug-investigate`

Purpose:

- solve a task end to end,
- orchestrate reads and writes,
- produce consistent outputs.

#### Layer 2: Referenced Knowledge

Each skill points to the cards it needs:

- facts for project shape,
- rules for allowed patterns,
- retros for known pitfalls,
- decisions for architectural rationale.

## Knowledge Base Content Model

### facts

Store project reality.

Examples:

- module boundaries
- tech stack
- navigation structure
- state management conventions already in use
- build variants and environments

Question answered:

"What exists?"

### rules

Store team constraints and standards.

Examples:

- Compose state hoisting rules
- ViewModel responsibilities
- naming policy
- testing minimums
- dependency direction rules

Question answered:

"How should new work be done here?"

### retros

Store learned experience.

Examples:

- repeated crash patterns
- rollout mistakes
- performance regressions
- bug postmortems

Question answered:

"What went wrong before, and how do we not do that again?"

### decisions

Store design rationale.

Examples:

- why navigation is structured this way
- why a module was split
- why one architectural style was rejected

Question answered:

"Why is the project like this?"

## Skill Responsibilities

### android-feature-dev

Input:

- feature request

Reads:

- module map
- relevant facts
- relevant rules
- past similar retros

Outputs:

- implementation plan
- impacted modules
- risks
- test checklist
- write-back candidates

### android-arch-review

Input:

- design proposal or diff

Reads:

- architecture overview
- dependency rules
- decisions
- known failure patterns

Outputs:

- boundary violations
- coupling risks
- state-management issues
- missing tests
- recommendation

### android-onboarding

Input:

- project or module name

Reads:

- overview docs
- facts cards
- decisions cards

Outputs:

- reading path
- important entry points
- mental model of the module
- glossary of local project terms

### android-bug-investigate

Input:

- crash, logs, repro steps, user report

Reads:

- relevant facts
- retros
- known failure modes
- release and environment context

Outputs:

- root cause hypotheses
- likely files / modules
- validation steps
- regression risks
- retro write-back

## Recommended Directory Structure

```text
docs/
  kb/
    overview/
      architecture.md
      module-map.md
      android-development-guide.md
    facts/
      module-app.md
      navigation-structure.md
      build-variants.md
    rules/
      compose-state-rules.md
      viewmodel-boundary.md
      testing-minimum.md
    retros/
      auth-token-refresh-loop.md
      startup-regression.md
    decisions/
      adr-001-module-boundary.md
      adr-002-navigation-choice.md

skills/
  android-feature-dev/
  android-arch-review/
  android-onboarding/
  android-bug-investigate/

templates/
  feature-plan-template.md
  arch-review-template.md
  bug-investigation-template.md
  onboarding-template.md

examples/
  feature-plan-example.md
  arch-review-example.md
  bug-investigation-example.md
  onboarding-example.md
```

## Knowledge Card Template

Each card should be small and explicit.

Suggested fields:

```markdown
# Title

## Type
fact | rule | retro | decision

## Scope
project | module | feature | cross-project

## Statement
The core fact / rule / lesson / decision

## Why It Matters
One short explanation

## Applies When
Concrete trigger conditions

## Source
Code path, discussion, incident, ADR, or author

## Related
Links to adjacent cards

## Last Reviewed
YYYY-MM-DD
```

## Write-back Mechanism

This is the whole game.

Every skill must end with a write-back check:

1. Did we learn a new fact?
2. Did we establish or refine a rule?
3. Did we discover a new pitfall?
4. Did we make a decision worth preserving?

If yes, the skill should propose one of:

- create a new knowledge card,
- update an existing card,
- add a retro,
- add an ADR entry.

Without this step, the knowledge base becomes read-only history and stops compounding.

## Success Criteria

The system is working when:

1. An agent can implement a feature with fewer project-specific mistakes.
2. An architecture review references project rules and past decisions instead of generic best practices.
3. A newcomer can understand a module through the onboarding skill without relying on tribal knowledge.
4. A bug investigation can reuse prior incident knowledge instead of starting from zero.
5. After each task, project memory gets sharper.
6. Skill outputs are consistent enough to review and compare across tasks.
7. New contributors can compare a real output against examples and see what "good" looks like.

## Distribution Plan

This should live inside the repository first.

Distribution model:

- primary channel: repo-native markdown under `docs/kb/` and `skills/`
- optional later channel: indexed retrieval layer or RAG system

CI / maintenance:

- lightweight markdown linting
- link checking
- stale-card review in PR or scheduled CI later

No heavy platform work is needed in v1.

## Open Questions

1. How much of the knowledge base should be cross-project reusable versus project-specific?
2. Should write-back be auto-applied by the agent or always user-approved first?
3. What is the right granularity for knowledge cards before retrieval becomes noisy?
4. Which Android conventions belong in reusable base cards versus repo-local rules?

## Next Steps

1. Create the `docs/kb/` skeleton.
2. Create the first 8-12 cards in `facts/` and `rules/`.
3. Define the four v1 skills as task workflows.
4. Add a write-back checklist to every skill.
5. Pilot on one real feature before expanding.

## What I noticed about how you think

- You prioritized AI / Agent first, which forced the design to become operational instead of literary.
- You ranked requirement implementation ahead of bug investigation, which is a strong signal that you care about delivery throughput more than post-facto cleanup.
- You ordered project facts before team conventions and historical context, which is usually the right call. Agents fail faster on missing facts than on missing philosophy.
- You chose a two-layer design on both sides. That avoids the classic mess where prompts become the knowledge base and the knowledge base becomes unreadable.
