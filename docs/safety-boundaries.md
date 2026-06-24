## Safety Boundaries

AI-assisted development can become difficult to govern when convenience is mistaken for proof of safety.

This repository assumes a more disciplined posture:

**AI can accelerate work, but boundaries should be explicit.**

## What safety boundaries are

Safety boundaries are the conditions that define where AI-assisted generation, modification, or review is appropriate, and where stricter handling is required.

They are not just about security.

Depending on the environment, safety boundaries may include:

- security-sensitive workflows
- infrastructure and deployment logic
- compliance or audit records
- generated code or generated artifacts
- formal verification outputs
- safety-critical logic
- externally governed interfaces
- source-of-truth documents maintained by other systems

## Why teams need explicit boundaries

If boundaries are only implicit, teams can end up with:

- inconsistent behavior
- review confusion
- hidden risk
- accidental overreach
- local assumptions nobody else can see

Explicit boundaries reduce ambiguity and improve review quality.

## Safety boundary categories

### 1. Safe-by-default areas

Examples:

- low-risk internal documentation
- draft helper scripts
- test scaffolding
- repetitive refactors with clear review coverage
- issue summaries or change explanations

These areas are often good starting points for adoption.

### 2. Review-sensitive areas

Examples:

- application logic with production impact
- authentication or authorization flows
- CI/CD workflow files
- infrastructure code
- migration logic
- error handling paths
- data transformation pipelines

These areas may still be appropriate for AI assistance, but require careful review and validation.

### 3. Restricted or deny-listed areas

Examples:

- generated code owned by another process
- certification evidence
- formal verification artifacts
- regulated traceability records
- release artifacts
- source-of-truth interface definitions
- files where tool-generated drift creates major risk
- any path explicitly marked as human-controlled only

These areas should typically be excluded or tightly controlled.

## Boundary questions teams should answer

Before scaling adoption, teams should ask:

1. Which files or workflows are safe by default?
2. Which require stricter review?
3. Which should be denied or limited?
4. Who decides when a new boundary is needed?
5. How are exceptions documented?
6. How are reviewers told a change is touching a sensitive boundary?

## Recommended practices

### Document the boundary

If an area is sensitive, say so in version-controlled guidance.

### Keep deny rules concrete

Do not write vague statements like “be careful around important files.”
List the file types, directories, workflows, or artifact classes that matter.

### Align boundaries with review flow

If a path is sensitive, the review process should reflect that. Boundaries that exist only in prose are weaker than boundaries connected to real workflow expectations.

### Be conservative where uncertainty is high

If the team is unsure whether an area is appropriate for AI-assisted modification, default to tighter review or explicit human-only handling until the risk is understood.

## Anti-patterns

Avoid:

- assuming all code is equally safe to generate or modify
- copying patterns from low-risk projects into heavily governed environments
- burying safety notes in onboarding docs where nobody sees them during real work
- defining boundaries once and never revisiting them
- using “AI is only assisting” as a reason to skip hard questions

## Operational guidance

When a change touches a boundary-sensitive area:

- call it out explicitly
- increase review attention
- validate assumptions
- confirm ownership
- document uncertainty rather than hiding it
- prefer smaller PRs and clearer explanations

## Success criteria

A safety boundary model is working when:

- engineers know where caution increases
- reviewers can identify sensitive changes quickly
- deny-listed or restricted areas are visible
- teams can expand adoption without pretending every path has equal risk
- convenience no longer silently overrides judgment
