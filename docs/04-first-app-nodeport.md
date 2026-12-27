# 04 — First app + NodePort

Video chapters: 33:51 Deploy your 1st app · 39:31 Expose with NodePort

## Deploy

This repo's first app is nginx, declared in
[manifests/01-nginx.yaml](../manifests/01-nginx.yaml): a Deployment
(2 replicas, resource requests/limits, readiness probe) plus a
ClusterIP Service.

```bash
kubectl apply -f manifests/00-namespace.yaml
kubectl apply -f manifests/01-nginx.yaml
kubectl get pods,svc -n practice -w   # Ctrl-C when Running
kubectl logs -n practice -l app=nginx --tail=20
```

Habit: read YAML before applying it. `kubectl explain deployment.spec`
documents any field.

## Reach it: port-forward (debugging)

```bash
kubectl port-forward -n practice svc/nginx 8080:80
curl http://localhost:8080
```

Port-forward is a manual tunnel for debugging — not how real users
reach an app.

## NodePort

A NodePort Service opens the same high port (30000–32767) on **every**
node; traffic to any node's IP on that port is forwarded to the pods.
[manifests/04-loadbalancer-demo.yaml](../manifests/04-loadbalancer-demo.yaml)
includes `whoami-nodeport` on port 30080:

```bash
kubectl apply -f manifests/04-loadbalancer-demo.yaml
curl http://<any-node-ip>:30080
```

Each response names the pod that answered — repeat the curl and watch
the hostname change as requests spread across replicas.

NodePort trade-offs: ugly ports, no TLS termination, no host routing.
Fine for homelab exposure; production uses LoadBalancer/Ingress
(next doc). On a VPS, open the NodePort in the provider firewall too.

## Config, separated from the image

[manifests/02-configmap.yaml](../manifests/02-configmap.yaml) +
[manifests/03-student-os.yaml](../manifests/03-student-os.yaml) show a
static app whose page content and env vars come from a ConfigMap:

```bash
kubectl apply -f manifests/02-configmap.yaml
kubectl apply -f manifests/03-student-os.yaml
kubectl exec -n practice deploy/student-os -- printenv | grep -E 'APP_|COURSE'
```

Change the ConfigMap, restart the deployment, page changes — same image.
Config separate from image is 12-factor in one rep.

## Checkpoint

You deployed an app, reached it two ways (port-forward, NodePort), and
can explain why the Service — not a pod IP — is the stable address.

Next: [05-loadbalancing-ingress.md](05-loadbalancing-ingress.md)
