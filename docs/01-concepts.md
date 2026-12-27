# 01 — Concepts: cluster, containers, k3s

Video chapters: 3:44 What is a cluster? · 5:56 What is Kubernetes? ·
6:16 What is a container? · 9:08 K3s (what is that?)

## Container

A container packages an app with its dependencies into an image that runs
the same everywhere. Unlike a VM it shares the host kernel, so it starts
in milliseconds and uses little RAM — which is why a Pi can run many.

- **Image** — immutable template (`nginx:1.27-alpine`).
- **Container** — a running instance of an image.
- **Registry** — where images live (Docker Hub, GHCR).

## Cluster

A cluster is a group of machines (**nodes**) managed as one computer.
You declare the desired state ("run 3 copies of whoami"); the cluster
continuously reconciles reality toward it. A node dies → its pods are
rescheduled elsewhere. That self-healing loop is the whole idea.

## Kubernetes (k8s)

The orchestrator. Core objects used in this repo:

| Object | Job |
|--------|-----|
| **Pod** | Smallest unit; one or more containers sharing a network namespace. Disposable — cattle, not pets. |
| **Deployment** | Declares replica count + pod template; handles rolling updates and rollback. |
| **Service** | Stable virtual IP/DNS name in front of pods. Types: ClusterIP, NodePort, LoadBalancer. |
| **Namespace** | Logical partition of the cluster (`practice` in this repo). |
| **ConfigMap** | Non-secret config injected as env vars or files. |
| **Ingress** | HTTP host/path routing into Services (Traefik on k3s). |

Control plane pieces: API server (everything talks to it via `kubectl`),
scheduler (places pods on nodes), controllers (reconcile loops), kubelet
(per-node agent), container runtime (containerd on k3s).

## k3s

[K3s](https://k3s.io/) is a certified Kubernetes distribution from SUSE
Rancher, packaged as a single ~70 MB binary:

- Bundles containerd, Traefik ingress, ServiceLB (Klipper), CoreDNS,
  metrics-server, local-path storage.
- Datastore: SQLite by default (single node), embedded etcd for HA.
- Runs on ARM (Pi) and x86, in 512 MB RAM.
- Same `kubectl`, same YAML as full Kubernetes — skills transfer 1:1.

Trade-off: opinionated defaults. For learning and homelab/small prod,
that is a feature.

## Checkpoint

You can explain, without notes: image vs container vs pod; what a
Deployment reconciles; why a Service exists if pods already have IPs
(pods are replaced, IPs change — the Service name does not).

Next: [02-install-k3s.md](02-install-k3s.md)
