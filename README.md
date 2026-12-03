# ConsoleNotification Workload

Deploys environment-specific OpenShift console notification banners
using Helm, reusable GitHub Actions workflows and Argo CD ApplicationSets.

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

- Helm lint and template validated for sbx, stg and prd.
- Reusable PR and push pipelines validated successfully.
- Sandbox deployment previously verified in Argo CD
  with Synced and Healthy status.

## Design Principles

- One workload Helm chart per repository.
- Separate workload configuration from reusable automation.
- Centralized ApplicationSet generation.
- Branch-based environment selection.
- No duplicated pipeline implementation.
- Clean-room workload implementation.

## Legacy Compatibility

The original manual workflow and gitops/values-sbx.yaml
are temporarily retained during migration.
