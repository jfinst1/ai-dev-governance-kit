# Readiness Checklist

Use this checklist before rolling out AI-assisted development to a team or pilot repo.

## Team readiness

- [ ] there is a clear owner for the initial rollout
- [ ] the team understands that AI assistance does not remove review responsibility
- [ ] there is agreement on pilot scope
- [ ] the team is willing to start small rather than standardize everything at once
- [ ] there is a path to collect feedback and refine the model

## Repo readiness

- [ ] a pilot repo or pilot set of workflows has been selected
- [ ] shared project context can be documented clearly
- [ ] repo-specific constraints are known or can be gathered
- [ ] review expectations for generated changes are understood
- [ ] the repo is not relying on undocumented tribal knowledge for critical workflows

## Governance readiness

- [ ] someone owns the global guidance layer
- [ ] someone owns repo-specific exceptions where needed
- [ ] baseline rules for quality, Git, and security posture exist
- [ ] sensitive or restricted areas have been identified
- [ ] the team understands what should not be handled casually by AI

## Workflow readiness

- [ ] AI-assisted work will still move through normal review channels
- [ ] PR expectations are clear
- [ ] branch protections or equivalent review controls remain in place
- [ ] testing and validation requirements are not being loosened
- [ ] reviewers know how to assess AI-assisted changes

## Role readiness

### Engineers

- [ ] know where shared context lives
- [ ] understand how to keep diffs reviewable
- [ ] understand when to slow down and validate carefully

### Tech leads

- [ ] know what is global versus local guidance
- [ ] know what needs stronger control
- [ ] know how adoption feedback will be collected

### PM and QA

- [ ] understand where they can benefit from the workflow
- [ ] understand that AI outputs may still be incomplete or overconfident
- [ ] understand what artifacts or requirements remain authoritative

## Practical rollout readiness

- [ ] the starter structure has been adapted to the real environment
- [ ] example commands and rules have been reviewed by humans
- [ ] the first pilot use case is specific and realistic
- [ ] the team has defined what “working” looks like for the pilot
- [ ] there is a date or trigger for reviewing what needs adjustment

## Stop and fix before rollout if

Pause and tighten the model if:

- nobody owns governance
- nobody can explain the review expectations
- the pilot scope is too broad
- sensitive boundaries are still vague
- people are treating AI adoption as a tooling shortcut instead of a workflow change
