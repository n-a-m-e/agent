# Agent

One reusable GitHub Actions workflow for objective-driven repository agents. It updates the existing AGENTS.md in the calling repository after pushes. No service, checkout, custom token, extra state file or fixed objective/agent count.

## Consume

Add `.github/workflows/rotate.yml` to a consumer (choose the desired branch):

```yaml
name: Rotate objective and agent
on:
  push:
    branches: [main]
permissions:
  contents: write
jobs:
  rotate:
    uses: n-a-m-e/agent/.github/workflows/rotate.yml@main
```

Use `@main` for shared updates, or pin a reviewed commit SHA for reproducibility. Allow the public reusable workflow in the caller's Actions settings and grant its workflow token contents: write. Branch protection must permit the assignment commit; the workflow does not bypass protection.

Declare unique objectives in the consumer's AGENTS.md:

```markdown
# Core objectives

- O1: Build the application.
- O2: Verify the application independently.
- O3: Minimise maintained code.

# Instructions

Work on the current objective using the current agent role if assigned.
Every work commit must end with one or more Objective: O1 trailers
using the objectives actually worked on. If a role is assigned, include
Agent-ID: agentN for that role. Do not fabricate work or attribution.
Preserve the declared objectives and the generated assignment lines.

## agent1 — Simplification

Remove unnecessary complexity.

## agent2 — Verification

Independently verify results.
```

Agent sections are optional. Omit them for objective-only operation.
The workflow inserts the current objective and optional current agent at the top. The agent's recurring prompt is simply: **Follow AGENTS.md and improve the repository.**

## Commit attribution

```text
Remove duplicated build configuration

Objective: O3
Agent-ID: agent1
```

Use separate Objective trailers for multiple objectives. Do not reuse retired IDs. Every pushed work commit should name at least one valid objective, including the adoption commit. The workflow checks commits delivered in the push event and marks the run failed for missing or unknown objectives; it cannot reject or rewrite an already accepted push. GitHub push payloads can truncate large batches, and this check validates attribution format, not whether the claimed work genuinely advances an objective.

Rotation examines only the latest 30 branch commits. It prefers unseen objectives and roles, then the least recently committed, randomly resolving ties. Automated assignment commits carry an Objective trailer for the assignment and Agent-Rotation: true so they are not mistaken for objective progress. Standard GITHUB_TOKEN pushes do not recursively run push workflows. Parallel agents may receive the same assignment until a new one is published; this is not a reservation service. The mutation uses expectedHeadOid to reject concurrent edits instead of overwriting them. A later push can refresh a failed assignment. There is no automatic retry or external state.

This repository provides the workflow but does not automatically install it into consumers.
