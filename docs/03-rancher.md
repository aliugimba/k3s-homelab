# 03 — Rancher (optional GUI)

Video chapter: 26:32 Rancher install (optional)

[Rancher](https://www.rancher.com/) is SUSE's Kubernetes management UI:
see nodes/pods/services visually, deploy apps from a catalog, manage
multiple clusters. It is optional — everything in this repo works with
`kubectl` alone — but a GUI helps build intuition early.

## Install (on the k3s cluster)

Rancher itself runs as pods, installed with Helm (see
[06-helm.md](06-helm.md) for Helm basics first if new).

```bash
# cert-manager (Rancher dependency)
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.16.2/cert-manager.yaml
kubectl -n cert-manager rollout status deploy/cert-manager

# Rancher
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
helm repo update
kubectl create namespace cattle-system
helm install rancher rancher-stable/rancher \
  --namespace cattle-system \
  --set hostname=rancher.<master-ip>.sslip.io \
  --set replicas=1 \
  --set bootstrapPassword=<choose-a-strong-password>
kubectl -n cattle-system rollout status deploy/rancher
```

Open `https://rancher.<master-ip>.sslip.io`, log in as `admin` with the
bootstrap password, and set a real password immediately. The local
cluster appears automatically; import others with the registration
command Rancher generates.

Notes:

- [sslip.io](https://sslip.io/) wildcard DNS resolves
  `anything.<ip>.sslip.io` to `<ip>` — no DNS setup for a homelab.
- Self-signed TLS warning in the browser is expected with this setup.
- Rancher is heavy for a single small Pi/VPS (~1 GB+ RAM). On a 2 GB
  node, skip it or expect pressure; `k9s` is the lightweight terminal
  alternative.

## Checkpoint

You can find the `practice` namespace, a Deployment, and its pods in the
Rancher UI — and you know the same objects via `kubectl get all -n practice`.

Next: [04-first-app-nodeport.md](04-first-app-nodeport.md)
