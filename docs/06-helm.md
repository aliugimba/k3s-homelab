# 06 — Helm

Video chapter: 54:14 Install Minecraft using a Helm chart

[Helm](https://helm.sh/) is the Kubernetes package manager. A **chart**
is templated manifests plus a `values.yaml` of knobs; installing a chart
creates a **release** you can upgrade and roll back as a unit.

## Install Helm

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh && ./get_helm.sh
helm version
```

## Template first, then install

Habit: render before you apply — a chart is just YAML with variables.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm template my-nginx bitnami/nginx -n practice | head -40
helm install my-nginx bitnami/nginx -n practice --set replicaCount=2
helm list -n practice
kubectl get pods -n practice -l app.kubernetes.io/instance=my-nginx
```

## Upgrade and roll back

```bash
helm upgrade my-nginx bitnami/nginx -n practice --set replicaCount=3
helm history my-nginx -n practice
helm rollback my-nginx 1 -n practice
helm uninstall my-nginx -n practice
```

## The video's Minecraft chart

The video installs a Minecraft server from a chart — same pattern,
bigger values file (world persistence, memory, NodePort for the game
port). Any chart works as the rep; pick one app you actually want
running and install it this way instead of raw YAML.

## Write your own chart (next level)

```bash
helm create student-os
# edit templates/ + values.yaml, then:
helm template student-os ./student-os
helm install student-os ./student-os -n practice
```

Packaging your own app as a chart is the bridge from practice to
deploying real projects repeatably.

## Checkpoint

You rendered a chart before installing, changed a value, upgraded, and
rolled back — and can explain chart vs release vs values.

Back to [exercises.md](../exercises.md) for the full 10 reps.
