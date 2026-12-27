# Kubernetes Exercises — 10 reps

Prereq: a running cluster — k3s per [docs/02-install-k3s.md](docs/02-install-k3s.md)
(or `kind create cluster --name practice`) — with `kubectl` pointed at it.
Exercises 1 (client part) and 8 also work with no cluster via
`--dry-run=client` / `helm template`.
Do them in order; each builds on the last. Expected outcome is stated —
if yours differs, that difference is the lesson, investigate before moving on.

## 1. Read a manifest before you run it
```bash
kubectl apply --dry-run=client -f manifests/01-nginx.yaml
kubectl explain deployment.spec.replicas
```
Expected: dry-run validates with no cluster contact; `explain` prints the
field docs. Habit: never apply YAML you have not read.

## 2. Create the namespace and deploy nginx
```bash
kubectl apply -f manifests/00-namespace.yaml
kubectl apply -f manifests/01-nginx.yaml
kubectl get pods,svc -n practice -w   # Ctrl-C when Running
```
Expected: 2 nginx pods `Running`, service `nginx` with a ClusterIP.

## 3. Reach the app
```bash
kubectl port-forward -n practice svc/nginx 8080:80
curl http://localhost:8080
```
Expected: nginx welcome HTML. You just did what a LoadBalancer/Ingress
does in production, by hand.

## 4. Logs and describe — first debugging move
```bash
kubectl logs -n practice -l app=nginx --tail=20
kubectl describe pod -n practice -l app=nginx | tail -30
```
Expected: access log lines from your curl; describe shows Events
(Scheduled, Pulled, Created, Started). Broken pod? Events first, always.

## 5. ConfigMap into a pod
```bash
kubectl apply -f manifests/02-configmap.yaml
kubectl apply -f manifests/03-student-os.yaml
kubectl exec -n practice deploy/student-os -- printenv | grep -E 'APP_|COURSE'
kubectl exec -n practice deploy/student-os -- cat /usr/share/nginx/html/index.html
```
Expected: env vars from the ConfigMap; the mounted index.html is the
ConfigMap content, not the image default. Config separate from image =
12-factor in one rep.

## 6. Scale it
```bash
kubectl scale -n practice deploy/nginx --replicas=5
kubectl get pods -n practice -l app=nginx
kubectl scale -n practice deploy/nginx --replicas=2
```
Expected: 5 pods, then 2. The Deployment controller reconciles to the
declared number — that loop is the whole idea of Kubernetes.

## 7. Kill a pod, watch it heal
```bash
kubectl delete pod -n practice -l app=nginx --field-selector=status.phase=Running | head -1
# or delete one by name:
kubectl get pods -n practice
kubectl delete pod -n practice <one-pod-name>
kubectl get pods -n practice -w
```
Expected: a replacement pod appears within seconds, new name, same
labels. Pods are cattle, not pets.

## 8. Helm: template, then install
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm template my-nginx bitnami/nginx -n practice | head -40   # render only, no cluster change
helm install my-nginx bitnami/nginx -n practice --set replicaCount=2
helm list -n practice
kubectl get pods -n practice -l app.kubernetes.io/instance=my-nginx
```
Expected: template prints full YAML (a chart is just templated
manifests); install creates a release; `helm list` shows it deployed.
No cluster? The `helm template` half still works.

## 9. Upgrade and roll back
```bash
kubectl set image -n practice deploy/nginx nginx=nginx:1.27-alpine
kubectl rollout status -n practice deploy/nginx
kubectl rollout history -n practice deploy/nginx
kubectl rollout undo -n practice deploy/nginx
kubectl rollout status -n practice deploy/nginx
```
Expected: rolling update with no downtime (old pods terminate as new
ones pass readiness); history shows 2 revisions; undo returns to the
previous image. Same with Helm: `helm upgrade` then `helm rollback`.

## 10. Break it on purpose, fix it, clean up
```bash
kubectl set image -n practice deploy/nginx nginx=nginx:does-not-exist
kubectl get pods -n practice -w        # watch ImagePullBackOff
kubectl describe pod -n practice -l app=nginx | tail -15
kubectl rollout undo -n practice deploy/nginx
kubectl get pods -n practice           # healthy again
# Cleanup:
helm uninstall my-nginx -n practice
kubectl delete namespace practice
kind delete cluster --name practice   # kind only; k3s: see docs/02 uninstall
```
Expected: `ImagePullBackOff` / `ErrImagePull` in STATUS, the exact
reason in Events; rollback restores service. Then everything is gone —
practice clusters are disposable by design.

## After these 10
- Ingress + a real hostname ([docs/05](docs/05-loadbalancing-ingress.md)), Secrets (and why base64 is not encryption),
  resource requests/limits, liveness/readiness probes, a Helm chart of
  your own for Student OS (`helm create student-os`), Argo CD GitOps.
  In that order.
