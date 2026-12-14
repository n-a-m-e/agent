# Agent

A reusable GitHub Actions workflow that selects the next objective and focus and regenerates AGENTS.md on pushes. No agent identities, external service, checkout, separate state file or custom token.

## Consume

Add .github/workflows/rotate.yml in the consumer, targeting its work branch:

```yaml
name: Rotate objective and focus
on:
  push:
    branches: [main]
permissions:
  contents: write
jobs:
  rotate:
    uses: n-a-m-e/agent/.github/workflows/rotate.yml@main
```

Allow the reusable workflow in Actions settings and permit the caller's GITHUB_TOKEN to write contents. Branch protection must permit the assignment commit. Pin a reviewed commit SHA instead of main if reproducible workflow versions are required.

## DIRECTION.md

The authoritative, collaboratively maintained objectives and focuses. Declare both sections using unique lowercase single-word identifiers followed by a short description, one bullet per line.

```markdown
# Objectives

- compilation: Compile applications on Linux.
- reproducibility: Independently reproduce application binaries.
- minimalism: Minimise maintained code.

# Focus

- simplification: Remove unnecessary complexity.
- research: Adopt existing upstream implementations.
- verification: Independently verify results.
```

## AGENTS.md

Generated entirely from DIRECTION.md, the selected objective and focus, and the shared instructions in the workflow. Contains the selected descriptions, all objectives for context, and the exact commit trailers. Do not edit it. The workflow does not read the previous content; it replaces the whole file atomically (or creates it if absent), skipping an identical output. No intermediate deletion commit is needed.

The recurring prompt is simply: **Follow AGENTS.md and improve the repository.**

## Commit attribution

```text
Remove obsolete compiler patch

Objective: minimalism
Focus: research
```

Every work commit must contain at least one valid value for each trailer. Repeat a trailer on separate lines for multiple values. Use Git trailers in a final paragraph separated by a blank line. The workflow checks commits supplied by the push event against current definitions; missing or unknown values fail the run, but do not reject an already accepted push. Large push payloads may be truncated. Attribution does not prove the claimed work.

## Rotation

The latest 30 branch commits provide history. Objectives and focuses are selected independently, prioritising unseen values and then the least recently used, with random ties. Generated assignment commits include both trailers plus Rotation: true and are excluded from progress history. GITHUB_TOKEN prevents recursive push triggers. Writes use expectedHeadOid to reject concurrent edits; a later push can refresh a failed update. Parallel sessions may receive the same assignment. No separate state or identity tracking is maintained.

This repository also runs the workflow on its own main branch. Other repositories must adopt DIRECTION.md and add the caller workflow; migrate any repository-specific safeguards before replacing their old AGENTS.md.
