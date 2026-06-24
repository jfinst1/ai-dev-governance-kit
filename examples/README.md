# Examples

This folder contains implementation examples that teams can adapt when rolling out AI-assisted development workflows.

These examples are intentionally conservative. They are meant to demonstrate structure and policy posture, not to bypass human review or imply production readiness out of the box.

## Included examples

### managed-settings.json

A sample managed settings file showing how a team might allow low-risk AI-assisted actions while denying direct interaction with protected branches, secrets, restricted artifacts, and other sensitive areas.

### github-actions/claude-review.yml

A sample CI workflow pattern for AI-assisted pull request review support. This example is designed to complement human reviewers by summarizing changes, calling out likely risk areas, and highlighting validation gaps.

## How to use these examples

- copy them into a pilot repo first
- adapt permissions and deny rules to your environment
- keep review and branch protection rules intact
- test the workflow with a small team before wider rollout
- document any repo-specific restrictions near the code that needs them

## Important reminder

Examples are not policy.

The point of these files is to accelerate thoughtful adoption, not to replace human judgment about security, compliance, reviewability, or release safety.
