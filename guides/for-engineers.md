# For Engineers

This guide is for engineers using Claude Code or similar coding assistants inside a team environment.

The goal is not just to make you “good at prompting.” The goal is to make AI-assisted work easier to review, easier to maintain, and easier for the rest of the team to understand.

## What good usage looks like

Good AI-assisted development usually looks like:

- using shared project context instead of relying only on memory
- keeping changes small and reviewable
- using AI for drafting, refactoring, analysis, and repetitive setup work
- validating outputs before treating them as real
- respecting repo-specific boundaries
- making it obvious what changed and why

## What not to do

Avoid using AI in ways that create extra work for the team.

Examples:

- generating large mixed-purpose diffs
- accepting code you do not understand
- using clever prompts that only work for you
- bypassing repo rules because “the AI already handled it”
- treating generated output as trusted without review
- making workflow changes without surfacing them to reviewers

## Practical workflow

A healthy team workflow often looks like this:

1. load or reference shared project context
2. define a narrow task
3. generate or refine a first pass
4. inspect the result carefully
5. run tests or validations
6. prepare a clean diff
7. open a reviewable PR with clear context

This keeps AI in the loop without putting it in charge.

## When AI is especially useful

AI can be high-leverage for engineers when used for:

- drafting helper functions
- explaining unfamiliar code paths
- summarizing diffs
- refactoring repetitive code
- generating test scaffolding
- converting rough ideas into structured first passes
- identifying review risks or missing validation steps

## When to slow down

Slow down when work touches:

- authentication or authorization
- infrastructure or deployment logic
- data migration paths
- safety-sensitive behavior
- generated artifacts
- compliance or audit evidence
- complex cross-service behavior
- files or paths marked as restricted

These areas are not automatically off-limits, but they require more care.

## Review mindset

Before proposing AI-assisted changes, ask:

- do I understand what this change does
- is the diff small enough to review easily
- did the assistant make assumptions I need to verify
- did it introduce hidden dependencies or side effects
- would another engineer understand this change from the PR alone

If the answer is no, refine the change before handing it to someone else.

## What reviewers need from you

Reviewers should not have to reverse-engineer your intent.

Make their job easier by providing:

- a clear change summary
- narrow PR scope
- notes on what you validated
- notes on what still needs human judgment
- a callout if the change touches a sensitive area

## Healthy posture

Use AI as an accelerator, not a substitute for engineering ownership.

The strongest engineers do not just generate output quickly. They shape it into something their team can trust, review, and maintain.
