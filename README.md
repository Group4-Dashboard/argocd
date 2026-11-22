# Group 4 - Dashboard Argo CD Configuration

This repository contains the Argo CD configuration for the Group 4 - Dashboard project.

It tells Argo CD:

- Which deployment repository to monitor
- Which environment to deploy to
- Which Argo CD project and permissions to use

## Environments

| Application | OpenShift project | Deployment path |
|---|---|---|
| `group4-test` | `env-group4-test` | `overlays/test` |
| `group4-showcase` | `env-group4-showcase` | `overlays/showcase` |

## Related repository

The Kubernetes and Kustomize manifests are stored in:

[Group4-Dashboard/deployments](https://github.com/Group4-Dashboard/deployments.git)

This includes the Deployments, Services, Routes, and environment-specific image versions.

## Deployment flow

1. CI builds and pushes a container image to GHCR.
2. CI updates the image version in the `deployments` repository.
3. Argo CD detects the change.
4. Argo CD deploys it to the correct OpenShift project.

Changes to the `dev` branch deploy to **test**.

Changes to the `main` branch deploy to **showcase**.

## Important

Do not add application manifests to this repository.

- Argo CD `Application` and `AppProject` resources belong here.
- Application deployment manifests belong in the `deployments` repository.
- Secrets and access tokens must not be committed to Git.
