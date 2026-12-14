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


## Scheduling

Rotation uses a dedicated branch-scoped concurrency group, `queue: max` and `cancel-in-progress: false`. GitHub can retain up to 100 pending runs in that group instead of replacing pending pushes. This preserves push-event attribution checks where possible. Each run still reads the latest branch head; overflow, runner capacity and API conflicts can prevent a run from completing. GitHub does not guarantee one run per commit or immediate runner allocation.

Do not put rotation behind a build-wide concurrency group. GitHub rejects `queue: max` combined with `cancel-in-progress: true` in the same group. Use cancellation for superseded builds in a separate group, and use dependencies to give rotation precedence over newly submitted builds. For example, a consumer with a real build matrix can extend its caller as follows (replace targets and the build command with the project's own):

```yaml
name: Rotate and build
on:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  rotate:
    permissions:
      contents: write
    uses: n-a-m-e/agent/.github/workflows/rotate.yml@main
  build:
    needs: rotate
    strategy:
      max-parallel: 2
      matrix:
        target: [linux, macos]
        include:
          - target: linux
            runner: ubuntu-24.04
          - target: macos
            runner: macos-15
    concurrency:
      group: build-${{ github.ref }}-${{ matrix.target }}
      cancel-in-progress: true
      queue: single
    runs-on: ${{ matrix.runner }}
    steps:
      - uses: actions/checkout@v4
      - run: ./build.sh
```

Set `max-parallel` according to the actual runner budget. It limits this matrix, not the account-wide number of active jobs. `needs: rotate` orders jobs in this workflow only and waits for successful rotation. Already-running jobs in other workflows can still occupy runners. Rotation itself has only one job, so no artificial matrix or dependency job is needed.

## DIRECTION.md

The authoritative, collaboratively maintained objectives and focuses. Declare both sections using unique lowercase single-word identifiers followed by a short description, one bullet per line. Optionally put a nonnegative integer weight in parentheses after the identifier. Omitted weights default to 1; zero disables selection without removing the identifier. Each section needs at least one positive weight. Weights are relative, not percentages, and need not sum to any particular value.

```markdown
# Objectives

- compilation: Compile applications on Linux.
- reproducibility: Independently reproduce application binaries.
- minimalism (2): Minimise maintained code.

# Focus

- simplification: Remove unnecessary complexity.
- research (3): Adopt existing upstream implementations.
- verification: Independently verify results.
```

## AGENTS.md

Generated entirely from DIRECTION.md, the selected objective and focus, and the shared instructions in the workflow. Contains the selected descriptions, all objectives for context, and the exact commit trailers. Do not edit it. The workflow does not read the previous content; it replaces the whole file atomically (or creates it if absent), skipping an identical output. No intermediate deletion commit is needed.

For repositories with mandatory project-specific safeguards, keep those in POLICY.md and pass `with: { policy: true }` to the reusable workflow. The complete policy is prepended to every generated AGENTS.md from the same immutable revision as DIRECTION.md. A missing or empty required policy fails regeneration rather than silently dropping safeguards. Human-defined constraints take precedence over weighted assignments; do not edit them without authorisation.

The recurring prompt is simply: **Follow AGENTS.md and improve the repository.**

## Commit attribution

```text
Remove obsolete compiler patch

Objective: minimalism
Focus: research
```

Every work commit must contain at least one valid value for each trailer. Repeat a trailer on separate lines for multiple values. Use Git trailers in a final paragraph separated by a blank line. The workflow checks commits supplied by the push event against current definitions; missing or unknown values fail the run, but do not reject an already accepted push. Large push payloads may be truncated. Attribution does not prove the claimed work.

## Rotation

Objectives and focuses are sampled independently using Python's random.choices with the declared relative weights. A weight of 3 is three times as likely to be selected as a weight of 1 within the same section. No commit-history lookup is needed. This controls assignment probabilities, not measured time or guaranteed short-term allocation. Generated assignment commits include both trailers plus Rotation: true. GITHUB_TOKEN prevents recursive push triggers. Writes use expectedHeadOid to reject concurrent edits; a later push can refresh a failed update. Parallel sessions may receive the same assignment. No separate state or identity tracking is maintained.

This repository also runs the workflow on its own main branch. Other repositories must adopt DIRECTION.md and add the caller workflow; migrate any repository-specific safeguards before replacing their old AGENTS.md.
