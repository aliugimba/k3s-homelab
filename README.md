# k3s Homelab — Kubernetes Practice

A hands-on Kubernetes practice repo built around [k3s](https://k3s.io/):
lightweight, production-grade Kubernetes in a single binary. Learn
clustering, containers, deployments, services, load balancing, ingress,
and Helm by doing — on a laptop, a cheap VPS, or a Raspberry Pi cluster.

## Inspiration / credit

This repo follows along with NetworkChuck's video
**[i built a Raspberry Pi SUPER COMPUTER!! // ft. Kubernetes (k3s cluster w/ Rancher)](https://youtu.be/X9fSMGkjtug)**.
Watch the video, then work the docs and exercises here. All credit for the
project idea and walkthrough structure goes to NetworkChuck; the notes,
manifests, and exercises in this repo are my own practice material.

## Why

- Kubernetes is the standard way teams run containerized apps; the skills
  transfer directly to cloud/DevOps/platform work.
- k3s makes it learnable on small hardware: one binary, built-in Traefik
  ingress and ServiceLB, SQLite or etcd datastore.
- A homelab cluster is disposable by design — break it, rebuild it, learn.

## Pick your path (no Pi required)

| Path | Cost | Best for |
|------|------|----------|
| **WSL2 on Windows** (Ubuntu) | Free | First reps on a machine you already own |
| **Cheap VPS** (1–2 vCPU, 2–4 GB RAM) | ~$5/mo | A real always-on node; public IP for ingress practice |
| **Raspberry Pi cluster** (4+ Pis, switch, USB power) | ~$300–500 | The video's build; true multi-node bare metal |
| **kind** (Kubernetes in Docker) | Free | Client-side practice anywhere Docker runs |

Multi-node (master + workers) needs either Pis, multiple VPSs, or VMs.
Single-node k3s teaches everything except node failure — start there.

## Repo map

```
.
├── docs/
│   ├── 01-concepts.md               # cluster, containers, k3s
│   ├── 02-install-k3s.md            # master + node: WSL2 / VPS / Pi
│   ├── 03-rancher.md                # Rancher GUI (optional)
│   ├── 04-first-app-nodeport.md     # first deploy + NodePort
│   ├── 05-loadbalancing-ingress.md  # LoadBalancer + Traefik ingress
│   └── 06-helm.md                   # Helm charts
├── manifests/
│   ├── 00-namespace.yaml
│   ├── 01-nginx.yaml                # Deployment + Service
│   ├── 02-configmap.yaml
│   ├── 03-student-os.yaml           # static app behind nginx
│   ├── 04-loadbalancer-demo.yaml    # whoami x3, LB + NodePort
│   └── ingress.yaml                 # host-based routing (Traefik)
├── exercises.md                     # 10 hands-on reps
├── LICENSE
└── README.md
```

## Quickstart

Prereqs: a Linux environment (WSL2 Ubuntu, VPS, or Pi OS 64-bit) and
`kubectl` ([install guide](https://kubernetes.io/docs/tasks/tools/)).

```bash
# 1. Install k3s (single node)
curl -sfL https://get.k3s.io | sh -

# 2. Use the bundled kubeconfig
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl get nodes

# 3. Deploy the practice apps
kubectl apply -f manifests/00-namespace.yaml
kubectl apply -f manifests/01-nginx.yaml
kubectl get pods,svc -n practice

# 4. Reach nginx
kubectl port-forward -n practice svc/nginx 8080:80
curl http://localhost:8080
```

Then work [exercises.md](exercises.md) in order.

## Roadmap — mirroring the video

- [ ] [Concepts: cluster, Kubernetes, containers, k3s](docs/01-concepts.md) (video 3:44–11:53)
- [ ] [Headless prep + k3s master install](docs/02-install-k3s.md) (11:53–23:12)
- [ ] [Join worker nodes](docs/02-install-k3s.md#join-worker-nodes) (23:12)
- [ ] [Rancher install (optional GUI)](docs/03-rancher.md) (26:32)
- [ ] [Deploy your first app](docs/04-first-app-nodeport.md) (33:51)
- [ ] [Expose it with NodePort](docs/04-first-app-nodeport.md#nodeport) (39:31)
- [ ] [Load balancing, visualized](docs/05-loadbalancing-ingress.md) (44:35)
- [ ] [Ingress + DNS routing](docs/05-loadbalancing-ingress.md#ingress) (50:59)
- [ ] [Helm chart install](docs/06-helm.md) (54:14)
- [ ] [10 exercises](exercises.md) — scale, heal, upgrade, rollback, break/fix

## Next after this repo

Ingress with a real domain + TLS (cert-manager), Secrets, resource
requests/limits, probes, writing your own Helm chart, Argo CD GitOps,
Prometheus + Grafana monitoring. In that order.

## License

[MIT](LICENSE)
