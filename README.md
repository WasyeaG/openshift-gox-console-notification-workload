# ConsoleNotification Workload

## Overview

This repository demonstrates environment-specific OpenShift
infrastructure configuration using Helm, reusable GitHub Actions
workflows and Argo CD ApplicationSets.

The implementation is covered by LI9INFRA-226 and builds on the
GitOps fundamentals demonstrated in LI9INFRA-159.

ConsoleNotification provides a simple and visible example of
branch-based infrastructure delivery across OpenShift environments.

The same Helm chart supports Sandbox, Staging and Production
through environment-specific values without duplicating chart logic.

## Objectives

- Implement one workload Helm chart per repository.
- Separate workload configuration from reusable automation.
- Support branch-based environment selection.
- Generate ApplicationSets using shared templates.
- Validate infrastructure delivery through Argo CD.

## GitOps Architecture

```mermaid
flowchart TD
    A["ConsoleNotification Workload"]
    B["Reusable GitHub Actions Workflows"]
    C["Reusable ApplicationSet Template"]
    D["Rendered ApplicationSet"]
    E["Separate Authorized Deployment"]
    F["Argo CD ApplicationSet Controller"]
    G["Generated Argo CD Application"]
    H["OpenShift ConsoleNotification"]

    A --> B --> C --> D --> E --> F --> G --> H
```

The workload repository defines what is deployed.
The shared workflows and ApplicationSet template provide
reusable validation, rendering and cluster selection.

## Repository Structure

    .github/workflows/
      pr-cd.yaml
      push-cd.yaml
    applicationset/
      values-common.yaml
      values-sbx.yaml
      values-stg.yaml
      values-prd.yaml
    charts/console-notification/
      Chart.yaml
      values.yaml
      values-sbx.yaml
      values-stg.yaml
      values-prd.yaml
      templates/console-notification.yaml

## Environment Configuration

| Branch | Environment | Notification Text | Background |
|---|---|---|---|
| sbx | Sandbox | GOX Sandbox | Blue |
| stg | Staging | GOX Staging | Yellow |
| main | Production | GOX Production | Red |

The Helm chart controls the notification name, text, banner location,
text color, background color and optional link.

ConsoleNotification is a cluster-scoped OpenShift resource.

The environment-specific values control the appearance of the
console banner while the underlying Helm templates remain unchanged.

Sandbox serves as the validated reference implementation.
Staging and Production configurations support the intended
branch-based promotion strategy.

## GitOps Integration

This repository defines the workload and its ApplicationSet values.

Reusable GitHub Actions workflows determine the target environment
and source revision, validate the Helm chart and render the ApplicationSet.

The reusable ApplicationSet template selects registered Argo CD
clusters using the following label:

    gox.li9.com/environment

Argo CD generates Applications and reconciles the workload
on the selected clusters after the ApplicationSet is deployed.

## Reusable Components

- [Reusable GitOps Workflows](https://github.com/WasyeaG/openshift-gox-reusable-gitops-workflows)
- [Reusable ApplicationSet Template](https://github.com/WasyeaG/openshift-gox-applicationset-template)

## Workflow Behavior

- Pull request: validate and render proposed changes.
- Push: resolve the environment and revision, validate and render.
- Deployment: separate ApplicationSet application step.

PR and push workflows do not directly modify OpenShift resources.

## Local Validation

Validate and render all three environments:

    for env in sbx stg prd; do
      helm lint charts/console-notification \
        -f charts/console-notification/values-${env}.yaml

      helm template console-notification \
        charts/console-notification \
        -f charts/console-notification/values-${env}.yaml
    done

## Validation Results

| Validation | Result |
|---|---|
| Helm lint - sbx, stg, prd | Passed |
| Helm template - sbx, stg, prd | Passed |
| Reusable pull request workflow | Passed |
| Reusable push workflow | Passed |
| GOX-SBX Application synchronization | Synced |
| GOX-SBX Application health | Healthy |
| GOX-SBX ConsoleNotification | Verified |

The Sandbox Application was verified using the sbx branch.

The validated ApplicationSet is gox-sbx-console-notification
and the generated Application is console-notification-gox-sbx.

Staging and Production configurations have been rendered,
but promotion of the current implementation and live
deployment validation remain pending.


### Historical Deployment Evidence

The following screenshots were captured on July 22, 2026,
under LI9INFRA-182 during the original ConsoleNotification
ApplicationSet implementation, before the reusable architecture
was refactored.

#### Argo CD Application Validation

The generated ConsoleNotification Application was
successfully validated as Synced and Healthy.

![Argo CD ConsoleNotification Validation](docs/images/01-argocd-console-notification-validation.png)

#### OpenShift Console Validation

The environment-specific notification banner was
successfully displayed in the Sandbox OpenShift console.

![OpenShift Sandbox Banner](docs/images/02-openshift-sandbox-banner.png)

These screenshots demonstrate the original deployment
results and do not represent current cluster health or
validation of the latest repository revision.

## Design Principles

- One workload Helm chart per repository.
- Separate workload configuration from reusable automation.
- Centralized ApplicationSet generation.
- Branch-based environment selection.
- No duplicated pipeline implementation.
- Clean-room workload implementation.


## Next Stage - Reusable GitOps Workflows

This workload demonstrates environment-specific configuration
without embedding reusable pipeline logic in the workload repository.

The next component of the GitOps learning path explains how
environment selection, revision resolution, validation and
ApplicationSet rendering are centralized.

- Jira: LI9INFRA-224
- [Reusable GitOps Workflows](https://github.com/WasyeaG/openshift-gox-reusable-gitops-workflows)

## GitOps Learning Path

- [GitOps Foundations - NGINX Demo](https://gitlab.com/wasyea.gul/wasyea-nginx-gitops-demo)
- [Reusable GitOps Workflows](https://github.com/WasyeaG/openshift-gox-reusable-gitops-workflows)
- [Reusable ApplicationSet Template](https://github.com/WasyeaG/openshift-gox-applicationset-template)
- [Cert Manager Workload](https://github.com/WasyeaG/openshift-gox-cert-manager-workload/tree/sbx)
