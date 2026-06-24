## Adoption Metrics

AI-assisted development rollout should be evaluated by whether it improves team effectiveness while keeping review quality, safety, and accountability strong.

This document outlines simple, practical metrics teams can use during a pilot or early rollout.

## Principles

Good adoption metrics should be:

- lightweight
- understandable
- directly tied to workflow quality
- useful for deciding what to refine next

Do not overbuild this. A starter pilot does not need a giant analytics system.

## What to measure first

### 1. Onboarding experience

Questions to ask:

- how long did it take a new user to become productive
- where did people need more guidance
- what shared materials proved most useful
- did different people interpret the same process consistently

Signals:

- repeated setup questions
- inconsistent use of shared context
- confusion about what is shared versus repo-specific guidance

### 2. Review quality

Questions to ask:

- are AI-assisted PRs easier or harder to review
- are reviewers able to understand intent quickly
- are diffs staying focused and readable
- is team confidence in outputs increasing over time

Signals:

- PRs that are too large or mixed-purpose
- recurring reviewer comments on unclear assumptions
- weak validation notes
- repeated corrections for the same class of issues

### 3. Time saved in low-risk work

Questions to ask:

- where is AI clearly reducing repetitive effort
- what tasks are faster without reducing confidence
- what kinds of first-pass work are improving

Signals:

- faster scaffolding
- faster draft documentation
- clearer summaries
- quicker test outline creation
- reduced time spent on repetitive formatting or boilerplate work

### 4. Boundary clarity

Questions to ask:

- do people know what is safe by default
- do they know what needs tighter review
- do they know what is restricted
- are sensitive paths visible in practice

Signals:

- repeated questions about the same boundaries
- uncertainty around review-sensitive areas
- rules that exist in docs but are not referenced during real work

### 5. Local adaptation signals

Questions to ask:

- are teams creating useful local extensions to the shared model
- are repo-specific exceptions being documented well
- is the shared model flexible enough for real work

Signals:

- duplicated rules drifting over time
- teams inventing local guidance without documenting it
- parts of the starter structure being skipped because they do not fit current workflows

## Useful pilot review questions

At the end of a pilot, ask:

1. What improved clearly?
2. What became easier to review?
3. Where did guidance feel too vague?
4. Where did guidance feel too rigid?
5. What should move into shared standards?
6. What should stay repo-specific?
7. What would make the next rollout smoother?

## Metrics to avoid overvaluing

Be careful with vanity metrics such as:

- raw number of AI-generated lines
- raw number of AI interactions
- broad claims of “speed” without review impact
- adoption counts without quality signals

A team can use AI constantly and still be using it badly.

## Healthy success picture

The rollout is trending well when:

- onboarding is getting easier
- review quality is stable or improving
- low-risk work is moving faster
- boundaries are becoming clearer
- teams are asking better questions
- local exceptions are being documented instead of hidden
- trust in the workflow is increasing rather than decaying

## Signals to review

Treat these as indicators that the rollout needs refinement:

- review quality drops as speed rises
- AI-assisted changes create larger or noisier diffs
- people cannot explain the boundary model
- governance has no clear owner
- different teams are using completely different mental models
- convenience is overriding risk judgment

## Recommended cadence

A simple cadence is enough:

- check in during the pilot
- review metrics after the first real adoption cycle
- adjust the shared and local model based on actual usage patterns
- repeat when rollout expands to more teams or repos

The point is not measurement for its own sake.

The point is to learn where the system is helping, where it is drifting, and where it needs stronger structure.
