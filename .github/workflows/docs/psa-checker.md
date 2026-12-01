# Pod Security Standards Checker Reusable Workflow

Validates that Helm charts meet Kubernetes [Pod Security Standards (PSS)](https://kubernetes.io/docs/concepts/security/pod-security-standards/) using the [psa-checker](https://github.com/mozilla/psa-checker) tool.

## Overview

Checks rendered Helm chart manifests against a specified Pod Security Standard level (`privileged`, `baseline`, or `restricted`).

## Inputs

| Name        | Required | Type   | Default        | Description                                              |
| ----------- | -------- | ------ | -------------- | -------------------------------------------------------- |
| `pss_level` | false    | string | `"restricted"` | PSS level to check against: `privileged`, `baseline`, or `restricted` |
| `exclude_charts` | false | string | `""` | Whitespace-separated chart paths (as `<dir>/k8s/<chart>`) to skip, for charts of node-level system workloads that need host access |

## Prerequisites

**IMPORTANT**: This workflow requires rendered chart artifacts from the `validate-k8s-manifests` workflow. Use `needs: validate_k8s_manifests` when calling this workflow.

## Usage

### Basic usage with default (restricted) level

```yaml
name: Validate Kubernetes Manifests

on:
  pull_request:
    paths:
      - '**/k8s/**'

jobs:
  validate:
    uses: mozilla/deploy-actions/.github/workflows/validate-k8s-manifests.yml@main

  check-pss:
    needs: validate
    uses: mozilla/deploy-actions/.github/workflows/psa-checker.yml@main
```

### Custom PSS level

```yaml
name: Validate Kubernetes Manifests

on:
  pull_request:
    paths:
      - '**/k8s/**'

jobs:
  validate:
    uses: mozilla/deploy-actions/.github/workflows/validate-k8s-manifests.yml@main

  check-pss:
    needs: validate
    uses: mozilla/deploy-actions/.github/workflows/psa-checker.yml@main
    with:
      pss_level: baseline
```

### Skipping charts that can't meet any PSS level

Charts of node-level system workloads (node exporters, GPU driver installers, security agents) need host namespaces, `hostPath` volumes or `privileged` containers, which fail even `baseline`. Skip them instead of lowering the level for every chart:

```yaml
  check-pss:
    needs: validate
    uses: mozilla/deploy-actions/.github/workflows/psa-checker.yml@main
    with:
      exclude_charts: platform-shared/k8s/bootstrap
```

## Troubleshooting

If validation fails, review the workflow output to identify violations and consult the [Pod Security Standards documentation](https://kubernetes.io/docs/concepts/security/pod-security-standards/) for requirements.
