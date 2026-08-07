---
name: Autofix CI
description: Reproduces a failed CI test and opens a minimal stacked fix pull request.
on:
  workflow_dispatch:
    inputs:
      branch:
        description: Branch whose CI failure should be fixed
        required: true
        type: string
  workflow_run:
    workflows: [CI]
    types: [completed]
if: >-
  (github.event_name == 'workflow_dispatch' && inputs.branch != 'main' && inputs.branch != 'master') ||
  (github.event_name == 'workflow_run' && github.event.workflow_run.conclusion == 'failure' &&
  github.event.workflow_run.head_branch != 'main' && github.event.workflow_run.head_branch != 'master')
permissions:
  actions: read
  contents: read
  copilot-requests: write
engine: copilot
network: defaults
steps:
  - name: Check out the failing branch
    uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
    with:
      fetch-depth: 0
      persist-credentials: false
      ref: ${{ github.event.workflow_run.head_branch || inputs.branch }}
safe-outputs:
  create-pull-request:
    draft: false
    preserve-branch-name: true
    allowed-files:
      - app/src/domain.mjs
    allowed-base-branches:
      - ${{ github.event.workflow_run.head_branch || inputs.branch }}
---

# Autofix CI

Fix the test failure on the branch that was checked out before this agent started.

1. Read `notes/ci-fix-guide.md` before changing any code and follow it.
2. The failing branch is already checked out by the workflow: on automatic runs it is the branch of the failed CI run, and on manual runs it is the `branch` input. Determine its name by running `git rev-parse --abbrev-ref HEAD` and confirm the working tree with `git status`.
3. Do not fetch branches, switch branches, or reconstruct changes on `main`. Without the pre-run checkout, a `workflow_run` would check out healthy `main`, and the sandbox cannot fetch the failed branch itself, so treat the already-checked-out branch as the only source of truth.
4. Reproduce the failure with `cd app && npm test`.
5. Read the failing assertion carefully, then find and make the smallest source fix needed in `app/src/domain.mjs`. Avoid unrelated changes, generated-file updates, test changes, or hidden failures.
6. Run `cd app && npm test` again and require it to pass.
7. Use `create_pull_request` to open the fix as a non-draft stacked pull request. Set `base` to the failing branch, never `main` or `master`, and set `branch` to `<failing-branch>-fix`. Include the test command and result in the pull request body.
8. If no source change is needed or the failure cannot be reproduced, call `noop` with a brief explanation instead of opening a pull request.
