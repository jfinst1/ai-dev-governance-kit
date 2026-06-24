# Repository Strategy

One of the biggest practical questions in team adoption is where AI guidance should live.

This repository recommends a **hybrid model**:

- keep global standards in one shared place
- keep repo-specific constraints close to the repo that needs them

This approach balances consistency with flexibility.

## Why not centralize everything?

A fully centralized model is attractive at first because it feels neat and easy to control.

But over time it creates problems:

- local repo context gets lost
- sensitive exceptions become invisible
- engineering teams start working around the shared model
- the governance layer becomes too generic to be useful

Centralization is good for standards that truly apply everywhere. It is weak for edge cases.

## Why not put everything in every repo?

A fully distributed model also has obvious costs:

- standards drift
- duplicated content diverges
- onboarding becomes inconsistent
- cross-team adoption becomes harder to manage
- every repo re-solves the same governance problems

Distribution is good for local constraints. It is weak for shared consistency.

## Recommended hybrid model

### Centralized layer

Keep shared assets in a central governance repo or shared source of truth.

Examples:

- baseline `CLAUDE.md`
- reusable command patterns
- global rule templates
- onboarding docs
- training materials
- managed settings examples
- generic review and rollout guidance

### Local layer

Keep repo-specific content in the repo that needs it.

Examples:

- repo-specific `CLAUDE.md` additions
- service-specific architecture notes
- deny-list rules for generated artifacts
- local testing and deployment constraints
- team-specific workflow rules
- sensitive boundary notes

## Decision heuristic

Use this simple rule:

### Put it in the shared layer if:

- it applies across many repos
- it reflects a cross-team standard
- it is useful for onboarding
- it should stay versioned in one place
- duplication would cause drift

### Put it in the local layer if:

- it only matters for one repo or service
- it depends on local architecture
- it reflects a special workflow or exception
- it protects a sensitive boundary
- it would be misleading if generalized

## Common patterns

### Pattern 1: Shared baseline + local override

A central repo defines the baseline structure and rules.
Each product repo adds its own local context and constraints.

This is often the most maintainable pattern.

### Pattern 2: Shared templates + copied local adoption

A central repo holds starter templates.
Each team copies and adapts them into their own repo.

This is simple but requires teams to manage drift intentionally.

### Pattern 3: Shared governance repo + documented local links

A central repo defines ownership, rules, and rollout guidance.
Each team keeps a minimal local `.claude/` structure with links or references to the shared model where appropriate.

This works well when standardization matters but repos differ significantly.

## Risks to watch

A good repo strategy should actively guard against:

- duplicated rules drifting over time
- local exceptions that never get documented
- central governance becoming too abstract
- teams bypassing the shared model because it is too rigid
- sensitive repo constraints being omitted from local guidance

## Suggested starting point

For most teams, the safest start is:

1. create a central starter repo
2. define baseline rules and commands there
3. pilot with one or two real repos
4. add local repo-specific guidance where it becomes necessary
5. revisit the split between global and local after the pilot

## Success criteria

Your repo strategy is working when:

- engineers know what is global and what is local
- new repos can adopt the model quickly
- sensitive exceptions are documented near the code
- shared standards stay consistent
- teams can adapt the system without forking the whole governance approach
