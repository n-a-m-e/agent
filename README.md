# Agent

A reusable GitHub Actions workflow that selects the next objective and focus and updates the consumer's existing AGENTS.md on pushes. No identities, external service, checkout, extra state file or custom token.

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

## AGENTS.md

Declare both sections using unique lowercase single-word identifiers followed by a short description, one bullet per line. The sections contain only their declarations. Other instructions belong under another heading.

```markdown
# Objectives

- compilation: Compile applications on Linux.
- reproducibility: Independently reproduce application binaries.
- minimalism: Minimise maintained code.

# Focus

- simplification: Remove unnecessary complexity.
- research: Adopt existing upstream implementations.
- verification: Independently verify results.

# Instructions

Follow the current objective and focus. End every work commit with
Objective and Focus trailers naming the actual work. Preserve the
objectives and leave generated assignment lines to the workflow.
```

GitHub writes the current objective and focus at the top of the file.
The recurring prompt is simply: **Follow AGENTS.md and improve the repository.**

## Commit attribution

```text
Remove obsolete compiler patch

Objective: minimalism
Focus: research
```

Every work commit must contain at least one valid value for each trailer. Repeat a trailer on separate lines for multiple values. Use Git trailers (a final paragraph separated by a blank line). The workflow checks commits supplied by the push event against the current definitions; missing or unknown values fail the run, but do not reject a push that GitHub has already accepted. Large push payloads may be truncated. Attribution does not prove the claimed work.

## Rotation

The latest 30 branch commits provide the history. Objectives and focuses are selected independently, prioritising unseen values and then the least recently used, with random ties. Generated assignment commits include both trailers plus Rotation: true and are excluded from progress history. GITHUB_TOKEN prevents recursive push triggers. Writes use expectedHeadOid and reject concurrent edits; a later push can refresh a failed update. Parallel sessions may receive the same assignment. No separate state or identity tracking is maintained.

This workflow is not installed into other repositories automatically. Consumers must adopt the format and add the caller.
