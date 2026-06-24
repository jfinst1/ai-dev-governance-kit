# Quick Reference

## What this starter kit is for

This kit helps teams adopt AI-assisted development in a way that is:

- shared
- reviewable
- governable
- adaptable
- safer than pure personal prompting habits

## Core model

### Shared context

Put important project context in version control.

Examples:

- project purpose
- architecture constraints
- review expectations
- workflow boundaries
- role guidance

### Shared rules

Write down what should apply across the team.

Examples:

- code quality expectations
- Git conventions
- security posture
- safety boundaries

### Local constraints

Keep repo-specific exceptions near the repo that needs them.

Examples:

- generated artifact deny rules
- service-specific workflows
- local deployment constraints
- sensitive paths

## Good default workflow

1. define a narrow task
2. use shared context
3. generate or refine a first pass
4. inspect assumptions
5. validate or test
6. prepare a clean diff
7. send it through normal review

## Safe posture reminders

- AI output is not automatically correct
- AI assistance should not bypass review
- small diffs are easier to trust than giant ones
- sensitive workflows need stronger boundaries
- explicit guidance beats personal habit

## Role reminders

### Engineers

Use AI to accelerate drafting, explanation, refactoring, and repetitive work.
Own the output before it reaches review.

### Tech leads

Own the rollout model, guidance shape, and governance split between shared and local rules.

### PM and QA

Use AI to improve clarity, handoff quality, and validation preparation.
Do not treat polished output as verified output.

## Warning signs

Watch for:

- giant AI-generated diffs
- undocumented local exceptions
- vague governance with no owner
- people treating convenience as proof of safety
- review quality dropping as speed increases

## Minimum viable adoption pattern

If you are starting small, do this first:

- create a baseline `.claude/` structure
- write a shared `CLAUDE.md`
- add quality, Git, and security rules
- identify restricted or sensitive areas
- pilot with one repo or one willing team
- refine based on real feedback

## What success looks like

A team is using AI well when:

- context is shared
- outputs are reviewable
- boundaries are visible
- roles are clear
- adoption improves consistency instead of creating chaos
