## /scaffold

Create an initial implementation scaffold for a requested component, workflow, or document while keeping the result reviewable, minimal, and easy to adapt.

### Objectives

- provide a clean starting point
- reduce repetitive setup work
- preserve clarity and maintainability
- avoid pretending the first draft is production-complete

### Scaffold style

When running this command:

- start with the smallest useful structure
- include only the files and sections needed for a credible first pass
- prefer explicit TODOs over fake completeness
- keep naming clean and conventional
- make extension points obvious

### Required output expectations

A scaffold should include:

- a short explanation of what was created
- the generated file or folder structure
- the initial contents needed to make the scaffold useful
- notes on what a human should fill in or verify next

### Example use cases

- new service or module skeleton
- CLI tool starter layout
- policy or governance doc skeleton
- test harness starter
- repo onboarding doc template

### Avoid

- excessive boilerplate
- speculative architecture
- hidden assumptions
- placeholder-heavy files that look finished but are not
- scaffolds that introduce unnecessary dependencies or abstractions

### Preferred posture

Treat scaffolding as acceleration, not completion.

The goal is to produce a sane first structure that a team can review, refine, and own.
