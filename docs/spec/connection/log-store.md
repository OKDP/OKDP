# Log store contract

This document defines version `1` of the `logs` contract. It follows the rules of [OKDP connection](../connection.md).

## 1. Purpose

The platform sends the logs of its cluster to stores outside OKDP: a log store, a SIEM, an archive. A collector is a platform component that reads these logs and sends them. This contract defines how a store is declared, what every entry carries, and how entries are delivered.

OKDP does not install or choose a store. Any store that receives OTLP over HTTP works, directly or through a component in front of it. Replacing a store changes its `connection` only. Installing one in the cluster of OKDP is not recommended, because the logs would be lost with the cluster they describe.

Each `connection` is one destination, written by hand in a platform namespace. No project gets one. The contract has no requirement for a `claim` and no `provisioner`, and gives no read access. Metrics and traces are out of scope.

## 2. Connection

| Property | Meaning |
|---|---|
| `endpoint` | Base URL of the OTLP/HTTP receiver, in `https`. Logs are sent to `<endpoint>/v1/logs`, in binary Protobuf, compressed with gzip or not |
| `secretRef` | Optional. Secret holding `headers`, in the format of `OTEL_EXPORTER_OTLP_HEADERS`, for example `Authorization=Bearer <token>` |
| `clientCertRef` | Optional. Secret holding `tls.crt` and `tls.key`, the client certificate and its key |
| `caRef` | Optional. Secret holding `ca.crt`, the CA of the store. Unset: the CA bundle of the collector |
| `types` | Optional. Values of `okdp.log.type` the destination receives, for example `[audit]` for a SIEM. Unset or empty: all of them |

- At least one of `secretRef` and `clientCertRef` is set. The identity they give can only write.
- The Secrets are in the namespace of the collector. When one changes, the collector uses the new value without any other change.

## 3. Entries

Every entry carries the time it was produced and these resource attributes:

| Attribute | Value |
|---|---|
| `k8s.cluster.uid` | UID of the `kube-system` namespace |
| `k8s.namespace.name` | Namespace of the pod that wrote the entry. For an entry about an object or data, the namespace that owns it. `_platform` when there is none |
| `okdp.log.type` | `audit`: who did what, or was refused it, for example a request to the Kubernetes API, a login or an access to data. Otherwise `application` in the namespace of a project (label `okdp.io/project`), and `infrastructure` everywhere else |

- The log of a pod also carries `k8s.pod.name`, `k8s.pod.uid` and `k8s.container.name`.
- The collector sets these attributes. It replaces any value a workload writes.

## 4. Delivery

- A collector sends each entry at least once to each destination that receives its type. A store can receive an entry twice.
- It keeps on disk, for each destination, the entries the store has not accepted yet. A destination that fails never stops the others.
- It counts in a metric, for each destination, the entries lost because the queue is full or because the store refuses them, even when the store refuses only a part of a request.

## 5. Removal

When a `connection` is removed, the collectors stop sending to its store. The entries not sent yet can be lost. The entries the store holds are not changed.
