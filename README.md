# Who Holds the Control Plane? Running Many Kubernetes Clusters Without Many Control Plane Machines

Two isolated tenant Kubernetes clusters, each with its own etcd, whose control planes run as **pods** in one management cluster with Kamaji. No control plane machines for the tenants: only worker nodes. Everything runs on one machine with kind.

![Lab architecture](docs/architecture.png)

Each tenant's control plane (API server, scheduler, controller manager, Konnectivity) runs as a pod in the management cluster, with its own etcd. Workers are containers on the `kind` network that join through a MetalLB IP. On macOS, `kubectl` goes through a port-forward on `127.0.0.1` (Step 4b).

Each step is **one block**: paste it, wait for it to return, move on.

## Before you start

- Linux host with Docker, 4 CPU cores, 8 GB of free RAM, 20 GB of disk
- `kind` v0.33.0, `kubectl`, `helm`
- **macOS:** works too, with Docker Desktop. Follow the same steps, plus [Step 4b](#step-4b-macos-only-reach-the-tenant-api-servers-through-localhost) after Step 4.

```bash
git clone -b kamaji-only https://github.com/anishbista60/kamaji-hami-workshop.git
cd kamaji-hami-workshop
```

Run everything from this folder. Plain `kubectl` talks to the **management cluster**; `kubectl --kubeconfig tenant-a.kubeconfig` talks to **tenant-a**.

## Versions

| Component | Version |
|---|---|
| Management cluster | Kubernetes v1.37.0 (kind v0.33.0) |
| Tenant clusters + workers | Kubernetes v1.37.0 |
| cert-manager | v1.21.2 |
| MetalLB | v0.16.1 (FRR-K8s mode) |
| Kamaji | chart `0.0.0+latest`, image `26.12.2-edge` |
| etcd (one per tenant) | chart `kamaji-etcd` 0.19.0 (etcd 3.6.12) |
| Calico (in tenants) | v3.31.2 |

## What's in this folder

```text
manifests/
├── kind-config.yaml        management cluster (kindest/node v1.37.0, pinned digest)
├── metallb-pool.yaml       LoadBalancer IP range for tenant API servers
├── kamaji-values.yaml      pins the Kamaji image, turns off the shared etcd
├── tenant-a/               etcd values + TenantControlPlane
└── tenant-b/               etcd values + TenantControlPlane
```

Upstream components (cert-manager, MetalLB, Calico, Kamaji) are installed from their release URLs and Helm repos.

---

## Step 1: Management cluster, cert-manager and MetalLB

```bash
kind create cluster --config manifests/kind-config.yaml

kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.2/cert-manager.yaml
kubectl -n cert-manager wait pod --all --for=condition=Ready --timeout=300s

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.16.1/config/manifests/metallb-frr-k8s.yaml
kubectl -n metallb-system wait pod --all --for=condition=Ready --timeout=300s

docker network inspect kind | grep Subnet
```

`manifests/metallb-pool.yaml` uses `172.18.255.200-172.18.255.250`. If the IPv4 subnet printed above is not `172.18.0.0/16`, edit that file to a range inside your subnet, then apply it:

```bash
kubectl apply -f manifests/metallb-pool.yaml
```

## Step 2: Install Kamaji

```bash
helm repo add clastix https://clastix.github.io/charts
helm repo update

helm upgrade --install kamaji clastix/kamaji --version 0.0.0+latest \
  --namespace kamaji-system --create-namespace -f manifests/kamaji-values.yaml --wait --timeout 10m

kubectl -n kamaji-system get pods
```

## Step 2b: One etcd per tenant

Kamaji's shared etcd is turned off; each tenant gets its own etcd and DataStore.

```bash
helm upgrade --install etcd-tenant-a clastix/kamaji-etcd --version 0.19.0 \
  --namespace kamaji-system -f manifests/tenant-a/etcd-values.yaml --wait --timeout 10m
helm upgrade --install etcd-tenant-b clastix/kamaji-etcd --version 0.19.0 \
  --namespace kamaji-system -f manifests/tenant-b/etcd-values.yaml --wait --timeout 10m

kubectl get datastores
kubectl -n kamaji-system get pods -l application=kamaji-etcd
```

Expect two DataStores and two etcd pods.

## Step 3: Create the tenant control planes

```bash
kubectl create namespace tenants
kubectl apply -f manifests/tenant-a/tenant-control-plane.yaml
kubectl apply -f manifests/tenant-b/tenant-control-plane.yaml

kubectl -n tenants wait tcp/tenant-a --for=jsonpath='{.status.kubernetesResources.version.status}'=Ready --timeout=600s
kubectl -n tenants wait tcp/tenant-b --for=jsonpath='{.status.kubernetesResources.version.status}'=Ready --timeout=600s

kubectl -n tenants get secret tenant-a-admin-kubeconfig -o jsonpath='{.data.admin\.conf}' | base64 -d > tenant-a.kubeconfig
kubectl -n tenants get secret tenant-b-admin-kubeconfig -o jsonpath='{.data.admin\.conf}' | base64 -d > tenant-b.kubeconfig
```

Each tenant control plane is one pod (API server, scheduler, controller manager, Konnectivity) exposed on a MetalLB IP.

## Step 4: Start the two worker containers

Each worker is a `kindest/node` container that joins its tenant with `kubeadm`.

```bash
docker run -d --name tenant-a-worker --hostname tenant-a-worker --network kind --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  --tmpfs /tmp --tmpfs /run -v /var -v /lib/modules:/lib/modules:ro \
  kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5

docker run -d --name tenant-b-worker --hostname tenant-b-worker --network kind --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  --tmpfs /tmp --tmpfs /run -v /var -v /lib/modules:/lib/modules:ro \
  kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5

docker exec -i tenant-a-worker sh -c 'cat > /root/tenant.kubeconfig' < tenant-a.kubeconfig
docker exec -i tenant-b-worker sh -c 'cat > /root/tenant.kubeconfig' < tenant-b.kubeconfig
```

## Step 4b (macOS only): reach the tenant API servers through localhost

**On Linux, skip this step.**

Your Mac can't reach the MetalLB IPs inside Docker's VM, so tenant `kubectl` times out. This block port-forwards each tenant API server to `127.0.0.1` and fixes kube-proxy for Docker Desktop.

```bash
# Workers: the original kubeconfig (MetalLB IP), straight from the secret
kubectl -n tenants get secret tenant-a-admin-kubeconfig -o jsonpath='{.data.admin\.conf}' | base64 -d \
  | docker exec -i tenant-a-worker sh -c 'cat > /root/tenant.kubeconfig'
kubectl -n tenants get secret tenant-b-admin-kubeconfig -o jsonpath='{.data.admin\.conf}' | base64 -d \
  | docker exec -i tenant-b-worker sh -c 'cat > /root/tenant.kubeconfig'

# This Mac: the local kubeconfigs go through localhost
kubectl --kubeconfig tenant-a.kubeconfig config set-cluster tenant-a --server=https://127.0.0.1:16443
kubectl --kubeconfig tenant-b.kubeconfig config set-cluster tenant-b --server=https://127.0.0.1:26443

kubectl -n tenants port-forward svc/tenant-a 16443:6443 > /dev/null 2>&1 &
kubectl -n tenants port-forward svc/tenant-b 26443:6443 > /dev/null 2>&1 &
sleep 3

# Docker Desktop VM: set conntrack max to exactly what kube-proxy wants (see below)
docker run --rm --privileged --net=host alpine sh -c \
  'v=$((32768 * $(nproc))); [ $v -lt 131072 ] && v=131072; sysctl -w net.netfilter.nf_conntrack_max=$v'

docker exec tenant-a-worker grep server /root/tenant.kubeconfig
docker exec tenant-b-worker grep server /root/tenant.kubeconfig
kubectl --kubeconfig tenant-a.kubeconfig get ns
kubectl --kubeconfig tenant-b.kubeconfig get ns
```

- The `grep` lines should print the MetalLB IPs (`172.18.255.20x`), not `127.0.0.1`. If not, rerun this block.
- New terminal, or `connection refused`? Restart the port-forwards:

```bash
pkill -f 'port-forward svc/tenant-'
kubectl -n tenants port-forward svc/tenant-a 16443:6443 > /dev/null 2>&1 &
kubectl -n tenants port-forward svc/tenant-b 26443:6443 > /dev/null 2>&1 &
```

- kube-proxy in `CrashLoopBackOff` (`nf_conntrack_max: permission denied`), e.g. after Docker Desktop restarts? Rerun the `sysctl` line, then `kubectl --kubeconfig tenant-a.kubeconfig -n kube-system delete pod -l k8s-app=kube-proxy` (same for tenant-b).

## Step 5: Join tenant-a's worker and install Calico

```bash
JOIN_A=$(docker exec tenant-a-worker kubeadm token create --print-join-command --kubeconfig /root/tenant.kubeconfig)
echo "$JOIN_A"
docker exec tenant-a-worker bash -c "$JOIN_A --ignore-preflight-errors=all"

kubectl --kubeconfig tenant-a.kubeconfig apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/calico.yaml
kubectl --kubeconfig tenant-a.kubeconfig wait node --all --for=condition=Ready --timeout=300s
kubectl --kubeconfig tenant-a.kubeconfig get nodes -o wide
```

Calico runs inside the tenant and uses the tenant's pod range, `10.244.0.0/16`.

## Step 6: Join tenant-b's worker and install Calico

```bash
JOIN_B=$(docker exec tenant-b-worker kubeadm token create --print-join-command --kubeconfig /root/tenant.kubeconfig)
echo "$JOIN_B"
docker exec tenant-b-worker bash -c "$JOIN_B --ignore-preflight-errors=all"

kubectl --kubeconfig tenant-b.kubeconfig apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/calico.yaml
kubectl --kubeconfig tenant-b.kubeconfig wait node --all --for=condition=Ready --timeout=300s
kubectl --kubeconfig tenant-b.kubeconfig get nodes -o wide
```

## Clean up

```bash
docker rm -f tenant-a-worker tenant-b-worker
kind delete cluster --name kamaji
rm -f tenant-a.kubeconfig tenant-b.kubeconfig
```

On macOS, also stop the port-forwards from Step 4b:

```bash
pkill -f 'port-forward svc/tenant-'
```
