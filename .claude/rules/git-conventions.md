## Rule: Git and Change Management Conventions

AI-assisted work should fit the team's existing Git and review workflow rather than creating a parallel process.

### Core expectations

- prefer small, reviewable changes over large mixed-purpose diffs
- keep commits logically grouped
- preserve traceability between intent and change set
- make proposed changes easy for reviewers to understand
- avoid unnecessary file churn

### Branch and PR behavior

When suggesting workflow patterns:

- assume feature branches or equivalent reviewable change paths
- assume pull requests or merge requests remain the normal review mechanism
- assume human reviewers retain approval authority
- keep PR scope narrow when possible
- call out when generated changes should be split into multiple PRs

### Commit guidance

Suggested commits should:

- reflect a single clear purpose
- avoid bundling unrelated cleanup with functional changes
- use readable, descriptive commit messages
- preserve context for future maintainers

Good examples:

- `add input validation to telemetry parser`
- `refactor alert deduplication for readability`
- `document review boundaries for generated changes`

Avoid:

- `misc fixes`
- `update stuff`
- giant multi-purpose commits that mix refactor, feature, and formatting changes

### Reviewability standards

Generated code or docs should be organized so reviewers can answer:

- what changed
- why it changed
- what assumptions were made
- what risks or tradeoffs exist
- what still needs human verification

### Change hygiene

Do not:

- rewrite unrelated files without reason
- reformat large areas of code unless that is the explicit goal
- create noisy diffs that obscure the real change
- recommend bypassing branch protections or review rules
- normalize direct-to-main workflows for non-trivial work

### Preferred posture

AI should help teams produce cleaner diffs, clearer PRs, and better review discipline—not larger, noisier, or less accountable change sets.
