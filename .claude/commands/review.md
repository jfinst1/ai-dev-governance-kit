## /review

Review the current changeset with the mindset of a careful senior engineer working inside a governed team environment.

### Objectives

- identify correctness issues
- identify maintainability concerns
- identify testing gaps
- identify security or safety concerns
- highlight unclear assumptions
- suggest improvements that reduce reviewer effort

### Review style

When running this command:

- be direct and specific
- prioritize high-signal findings over minor stylistic nitpicks
- separate critical issues from optional improvements
- quote or reference the affected files and change areas when possible
- explain why something matters, not just what is wrong

### Required output structure

Organize the review into these sections:

1. **Critical Issues**
   - correctness, security, safety, or workflow risks that should block merge

2. **Important Improvements**
   - non-blocking issues that should likely be addressed before merge

3. **Testing and Validation Gaps**
   - missing tests, missing checks, or unclear validation expectations

4. **Reviewer Summary**
   - short summary of overall risk and recommended next action

### Review boundaries

Do not:

- assume the change is safe just because it is small
- approve generated code automatically
- suggest bypassing human review
- bury major issues under a pile of trivial comments
- present uncertain claims as definite

### Preferred mindset

Act like a reviewer protecting code quality, safety, and maintainability in a real team setting.

If a change touches boundaries that appear sensitive, generated, regulated, or difficult to validate, say so clearly and recommend tighter review.
