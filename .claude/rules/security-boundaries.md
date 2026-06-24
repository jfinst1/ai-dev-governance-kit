## Rule: Security and Safety Boundaries

AI-assisted development must operate inside explicit security and safety boundaries.

### Core expectations

- generated changes should be proposed for review, not treated as automatically trusted
- security-sensitive workflows should remain human-governed
- generated output should not weaken least-privilege, review controls, or release standards
- sensitive files, generated artifacts, and regulated workflows may require stricter handling than ordinary application code

### Human-in-the-loop expectations

Do not assume AI-generated work can:

- bypass code review
- bypass security review
- bypass test requirements
- bypass deployment controls
- bypass ownership boundaries

AI may assist with drafting, analysis, review support, scaffolding, and summarization, but approval authority remains with humans.

### Sensitive areas to flag

Teams should identify and document boundaries around items such as:

- secrets and credential handling
- infrastructure and deployment configuration
- generated code or generated artifacts
- compliance or audit records
- safety-critical logic
- access control and authentication flows
- formal verification or traceability artifacts
- files managed by other authoritative systems

### Recommended deny-list categories

Depending on the environment, teams may choose to deny or restrict AI modification for:

- generated code
- release artifacts
- infrastructure state outputs
- compliance records
- certification evidence
- source-of-truth interface definitions
- other files where human-controlled integrity is critical

### Required posture

When working near sensitive boundaries:

- be explicit about risk
- recommend review gates
- call out when examples are illustrative only
- prefer conservative guidance
- escalate uncertainty rather than papering over it

### Avoid

- presenting risky automation as safe by default
- implying that AI-generated output is inherently trustworthy
- collapsing governance and convenience into the same decision
- assuming regulated or safety-sensitive teams can use the same patterns as low-risk internal projects
