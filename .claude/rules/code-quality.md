## Rule: Code Quality Expectations

When generating code, examples, workflows, or engineering guidance for this project, follow these baseline quality expectations.

### General principles

- prefer clarity over cleverness
- keep examples small but realistic
- use consistent naming
- avoid unnecessary abstractions
- write code and examples that are easy for teams to review and adapt
- optimize for maintainability over novelty

### Implementation guidance

- preserve separation of concerns
- favor explicit behavior over hidden magic
- include error handling where appropriate
- keep configuration external where practical
- avoid introducing dependencies without a clear reason
- do not generate placeholder-heavy examples that look complete but are not usable

### Review expectations

Generated output should be suitable for human review. That means:

- the intent should be obvious
- the change surface should be understandable
- assumptions should be visible
- edge cases should be called out when relevant
- testing expectations should be mentioned for non-trivial changes

### Documentation expectations

For non-trivial examples or workflows:

- explain what the example is for
- explain how to adapt it
- identify limitations
- note when a team should tighten or extend the pattern

### Avoid

- overengineered patterns
- vague pseudo-code presented as production-ready
- broad claims of correctness without caveats
- hidden side effects
- skipping validation or review language in examples involving production workflows
