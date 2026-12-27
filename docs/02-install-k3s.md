# 02 — Install k3s: master + nodes

Video chapters: 11:53 Headless prep · 19:07 K3s prep ·
20:43 Master setup · 23:12 Node setup

## Prep (all paths)

- 64-bit OS, hostname set per node (`k3s-master`, `k3s-node1`, …).
- Static IP or DHCP reservation per node (multi-node).
- Swap off (k3s tolerates it, Kubernetes prefers off):
  `sudo swapoff -a` and remove swap from `/etc/fstab`.
- Firewall: allow 6443/tcp (API) between nodes; 8472/udp (flannel VXLAN);
  10250/tcp (kubelet metrics).

### Path A — WSL2 (Windows, free)

```powershell
wsl --install -d Ubuntu
```

Inside Ubuntu, enable systemd (`/etc/wsl.conf`):

```ini
[boot]
systemd=true
```

Then `wsl --shutdown` from PowerShell, reopen Ubuntu, continue below.
Single-node only; great for first reps.

### Path B — VPS (~$5/mo)

Any Ubuntu 22.04/24.04 VPS with 2 GB+ RAM. SSH in, continue below.
You get a public IP, which makes NodePort/ingress practice real.
Harden SSH (keys only) before anything else.

### Path C — Raspberry Pi cluster (the video build)

- Pi 4/5, 4 GB+ RAM each, 64-bit Raspberry Pi OS Lite, headless:
  enable SSH and set hostname in Raspberry Pi Imager before first boot.
- Enable cgroups: append to `/boot/firmware/cmdline.txt`
  (older: `/boot/cmdline.txt`):
  `cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1`
- Wired ethernet through a switch; USB power hub sized for all Pis.

## Install the master (server)

```bash
curl -sfL https://get.k3s.io | sh -
sudo kubectl get nodes
```

That installs k3s as a systemd service with Traefik + ServiceLB.
Kubeconfig lands at `/etc/rancher/k3s/k3s.yaml`.

Use `kubectl` from your workstation instead of SSHing in:

```bash
scp user@<master-ip>:/etc/rancher/k3s/k3s.yaml ~/.kube/config
# edit server: https://127.0.0.1:6443 -> https://<master-ip>:6443
kubectl get nodes
```

## Join worker nodes

On the master, get the join token:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

On each worker:

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<master-ip>:6443 \
  K3S_TOKEN=<token-from-master> sh -
```

Verify from the master:

```bash
kubectl get nodes -o wide   # all nodes Ready
```

Treat the node token like a password — it joins machines to your
cluster. Never commit it to git.

## Uninstall (disposable by design)

```bash
# server
/usr/local/bin/k3s-uninstall.sh
# agent
/usr/local/bin/k3s-agent-uninstall.sh
```

## Checkpoint

`kubectl get nodes` shows every node `Ready`; you can say which machine
is the server and how a worker proved it belonged (token + API URL).

Next: [03-rancher.md](03-rancher.md)
