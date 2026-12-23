# Render and Diff Helm Charts Reusable Workflow

Renders Helm charts from both the base and head refs of a pull request and posts a diff as a PR comment showing what changes will be deployed.

## Overview

- Detects changed Helm charts in pull requests
- Renders charts with all values files (supports multi-layer configurations)
- Posts a unified diff as a PR comment, minimizing the previous diff comment on each push
- Publishes an HTML report named `helm-diff-html` in the PR’s Artifacts tab
- Uploads `diff.log` as an artifact and exposes it to later jobs

## Reading the HTML report

Each chart has a table of changed templates by values file. Select a line count to jump to
the corresponding unified diff. A dash means no change was reported for that combination.
Only values files with changes appear in the table.

Within a template, environments share a collapsible diff only when the complete hunks match,
including line numbers, context, and whitespace. File paths and timestamps are ignored.
If the output cannot be parsed, the report displays the original diff as plain text.

## Inputs

| Name | Type | Default | Description |
|---|---|---|---|
| `automerge_test` | boolean | `false` | Run conftest against the structured diff and set a `conftest test` commit status (Dependabot automerge) |

## Outputs

| Name | Description |
|---|---|
| `changes_found` | `'true'` when at least one rendered chart differs between base and head |
| `diff_artifact` | Name of the artifact containing `diff.log` (`helm-diff-<pr number>`), empty when nothing changed |

Chain a [`claude-review`](./claude-review.md) job on these outputs to have the diff reviewed:

```yaml
  claude-review:
    needs: diff-charts
    if: needs.diff-charts.outputs.changes_found == 'true'
    uses: mozilla/deploy-actions/.github/workflows/claude-review.yml@main
    permissions:
      contents: read
      pull-requests: write
      checks: read
      statuses: read
      id-token: write
    with:
      helm_diff_artifact: ${{ needs.diff-charts.outputs.diff_artifact }}
      anthropic_federation_rule_id: fdrl_xxxxxxxxxxxxxxxxxxxxxxxx # see docs/claude-review.md
      anthropic_service_account_id: svac_xxxxxxxxxxxxxxxxxxxxxxxx
```

The diff comment carries the hidden marker `<!-- helm-diff -->`; earlier diff comments (including
ones from before the marker existed) are minimized as outdated when a new one is posted.

## Usage

Call this workflow from your repository's pull request workflow:

```yaml
name: Review Helm Chart Changes

on:
  pull_request:
    paths:
      - '**/k8s/**'

jobs:
  diff-charts:
    uses: mozilla/deploy-actions/.github/workflows/diff-rendered-charts.yml@main
```

## Example Output

When changes are detected, a comment will be posted to the PR:

```diff
Changes found in Helm charts.

Changes found in chart: apps/k8s/my-service
--- shared/base-charts/apps/k8s/my-service/values-prod/my-service/templates/deployment.yaml
+++ shared/head-charts/apps/k8s/my-service/values-prod/my-service/templates/deployment.yaml
@@ -15,7 +15,7 @@
       containers:
       - name: my-service
-        image: my-service:v1.0.0
+        image: my-service:v1.1.0
```
