# OKDP engine

## 1. Purpose

OKDP requires an abstraction to describe components, their connections, and their deployment.

This abstraction must be readable by an engine.

## 2. Terms

| Term | Meaning |
|---|---|
| KRM | Kubernetes Resource Model |
| CRD | Custom Resource Definition |

## 3. Rules

### 3.1 CLI and operator

The engine must be compatible for integration into a fully offline CLI (with no connection to the Kubernetes API, remote Git repositories, OCI registries, etc.) as well as into an operator that reads KRM within the cluster via the use of CRDs.

### 3.2 Input format

All inputs must be in YAML format and comply with the KRM.

- `apiVersion` (required): Schema version of the object (e.g. 'okdp.io/v1alpha1').
- `kind` (required): Type of resource represented (in PascalCase).
- `metadata` (required): Standard metadata common to all KRM resources.
  - `name` (required): Unique name of the resource. Other properties are accepted but are optional.
- `spec` (required): Desired state of the resource. The list of accepted properties depends on the `kind`.
