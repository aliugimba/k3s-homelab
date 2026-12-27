# 05 — Load balancing + Ingress

Video chapters: 44:35 Load balancing visualized · 50:59 Ingress

## LoadBalancer Service

A `type: LoadBalancer` Service asks the platform for an external load
balancer in front of the pods. On cloud Kubernetes that provisions a
real cloud LB. On k3s, the built-in **ServiceLB (Klipper)** satisfies it
by binding the port on the node itself — no extra install.

[manifests/04-loadbalancer-demo.yaml](../manifests/04-loadbalancer-demo.yaml)
runs 3 `whoami` replicas behind `whoami-lb` (port 8080) so balancing is
visible:

```bash
kubectl apply -f manifests/04-loadbalancer-demo.yaml
kubectl get svc -n practice whoami-lb
for i in $(seq 1 6); do curl -s http://<node-ip>:8080 | grep -i hostname; done
```

Different hostnames across calls = requests landing on different pods
behind one stable address. That is load balancing.

Scale and watch it adapt:

```bash
kubectl scale -n practice deploy/whoami --replicas=5
kubectl get pods -n practice -l app=whoami
```

## Ingress

Ingress adds HTTP-aware routing: one entry point, many hostnames/paths,
TLS termination. k3s ships **Traefik** as the default ingress
controller, so [manifests/ingress.yaml](../manifests/ingress.yaml) works
out of the box. It routes:

- `student.<ip>.sslip.io` → student-os Service
- `whoami.<ip>.sslip.io` → whoami-lb Service

[sslip.io](https://sslip.io/) wildcard DNS resolves
`anything.<ip>.sslip.io` to `<ip>`, so no DNS setup is needed. First
replace `127.0.0.1` in the manifest with your node/VPS IP (or a real
domain you control):

```bash
kubectl apply -f manifests/ingress.yaml
kubectl get ingress -n practice
curl http://student.<node-ip>.sslip.io/
curl http://whoami.<node-ip>.sslip.io/
```

Same IP, same port 80, different app per hostname — that is what
Ingress buys over NodePort/LoadBalancer-per-app.

Production next step: a real domain + cert-manager for automatic
Let's Encrypt TLS.

## Checkpoint

You can contrast ClusterIP (internal only), NodePort (port on every
node), LoadBalancer (external LB / ServiceLB on k3s), and Ingress
(host/path routing + TLS) — and pick the right one for a given app.

Next: [06-helm.md](06-helm.md)
