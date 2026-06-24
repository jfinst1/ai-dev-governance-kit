## Workshop Outline

### Title

AI-Assisted Development Team Enablement Workshop

### Duration

Recommended length: 90 minutes to 3 hours depending on audience, maturity, and hands-on depth.

### Audience

- engineers
- tech leads
- platform or DevOps teams
- PM and QA partners
- cross-functional pilot groups

### Workshop goals

By the end of this workshop, participants should understand:

- why team AI adoption benefits from shared context and governance
- what belongs in a shared `.claude/` structure
- how AI-assisted work should fit the review process
- where safety and security boundaries need to be explicit
- how different roles interact with the workflow
- what the team’s next rollout step should be

## Suggested agenda

### 1. Why coordinated AI adoption matters
**Time:** 10–15 minutes

Topics:

- individual use versus team use
- common adoption patterns
- why governance matters
- why prompt skill alone is not enough

### 2. Core operating model
**Time:** 15–20 minutes

Topics:

- shared project context
- rules and commands
- Git and review expectations
- shared versus local guidance
- human-in-the-loop ownership

### 3. Safety and boundary model
**Time:** 10–20 minutes

Topics:

- safe-by-default areas
- review-sensitive areas
- restricted or deny-listed areas
- examples of what should trigger tighter review

### 4. Role-based adoption
**Time:** 15–20 minutes

Topics:

- how engineers should use the system
- what tech leads own
- where PM and QA fit
- how cross-functional coordination improves output quality

### 5. Hands-on exercise or walkthrough
**Time:** 20–45 minutes

Options:

- adapt the starter `.claude/` structure for a sample repo
- review a sample AI-assisted PR
- identify sensitive boundaries in a mock codebase
- draft a simple role-specific adoption plan

### 6. Pilot and next steps
**Time:** 10–15 minutes

Topics:

- pilot repo or pilot team selection
- ownership assignments
- what to measure
- how to refine the model after initial use

## Suggested exercises

### Exercise 1: Context review

Have the team read a sample `CLAUDE.md` and identify:

- what is useful
- what is too vague
- what local repo context is still missing

### Exercise 2: Rule classification

Give examples of workflows or files and ask participants to classify them as:

- safe by default
- review sensitive
- restricted or deny-listed

### Exercise 3: Role mapping

Ask engineers, leads, PM, and QA to identify:

- what they want from AI-assisted development
- what risks they want governed clearly
- what they need documented to trust the workflow

## Deliverables after the workshop

A strong workshop should leave behind:

- a pilot scope
- named owners
- an initial `.claude/` structure
- first-pass rule files
- a list of repo-specific or workflow-specific boundaries
- a follow-up refinement plan

## Success criteria

A workshop is successful when participants leave with:

- a shared vocabulary
- a practical rollout direction
- clearer review expectations
- better understanding of role boundaries
- a realistic next step instead of vague enthusiasm
