# Intro to Zarf

[Zarf](https://zarf.dev) is an open source tool for packaging and deploying software into air-gapped Kubernetes environments. It bundles everything your application needs — Helm charts, container images, manifests — into a single portable artifact that can be deployed without internet access.

In this tutorial, you'll build a Zarf package for [ArgoCD](https://argo-cd.readthedocs.io/) from scratch, deploy it to a local Kubernetes cluster, and access the ArgoCD dashboard.

## What You'll Learn

- How a `zarf.yaml` package definition is structured
- How to use `zarf dev find-images` to discover required container images
- How to build a Zarf package tarball
- How to deploy a Zarf package to a Kubernetes cluster

## Prerequisites

- [Zarf installed](https://docs.zarf.dev/getting-started/install/) and on your `PATH`
- A Kubernetes cluster

### Kubernetes Options

Any local cluster will work. Some common choices:

| Option | Notes |
|--------|-------|
| [k3d](https://k3d.io) | K3s in Docker — closest to the Instruqt lab environment |
| [kind](https://kind.sigs.k8s.io) | Well-documented, widely used in OSS tutorials |
| [Docker Desktop](https://docs.docker.com/desktop/kubernetes/) | Enable Kubernetes in settings |
| Existing cluster | Works as long as `kubectl` is configured |

Whichever you choose, verify your cluster is reachable before starting:

```bash
zarf tools kubectl cluster-info
```

Then initialize your cluster for with the required Zarf infrastructure:
```bash
zarf init
```

Select `y` to confirm deploying the package and `y` for the `git-server` component.

## Tutorial Structure

| Part | Description |
|------|-------------|
| [Part 1: Create a Zarf Package](./01-create-zarf-package/README.md) | Author a `zarf.yaml`, discover images, and build the package tarball |
| [Part 2: Deploy a Zarf Package](./02-deploy-zarf-package/README.md) | Deploy the package to your cluster and access ArgoCD |

Work through the parts in order — Part 2 depends on the package tarball produced in Part 1.
