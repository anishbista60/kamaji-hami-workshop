# Workshop: Multi-Tenant GPU Kubernetes with Kamaji and HAMi

Two isolated tenant clusters, each with one simulated **NVIDIA H100 80 GB**, sharing GPUs in slices through HAMi. Everything runs on one machine with kind; no real GPU is needed.

Based on the blog post: https://anishbista.org/blog/multi-tenant-gpu-kubernetes-on-a-laptop-kamaji-hami/

Run every command from this folder:

```bash
cd ~/kamaji-hami-workshop
```

## Versions

| Component | Version |
|---|---|
| kind | v0.33.0 |
| Management cluster | Kubernetes v1.37.0 |
| Tenant clusters + workers | Kubernetes v1.37.0 |
| cert-manager | v1.21.2 |
| MetalLB | v0.16.1 (FRR-K8s mode) |
| Kamaji | chart `0.0.0+latest`, image `26.12.2-edge` |
| Calico (in tenants) | v3.31.2 |
| HAMi | chart 2.11.1 |
| GPUs | HAMi mock device plugin, 1 × H100 80 GB per tenant |

## What's in this folder

```text
manifests/
├── kind-config.yaml              management cluster (kindest/node v1.37.0, pinned digest)
├── metallb-pool.yaml             LoadBalancer IP range for tenant API servers
├── kamaji-values.yaml            pins the Kamaji image
├── hami-values.yaml              node lock expires after 10s (lab only)
├── tenant-a/                     TenantControlPlane + GPU test pods
└── tenant-b/                     TenantControlPlane + GPU test pod
```

Upstream components (cert-manager, MetalLB, Calico, Kamaji, HAMi, the mock device plugin) are installed straight from their release URLs and Helm repos.

Plain `kubectl` talks to the **management cluster**. `kubectl --kubeconfig tenant-a.kubeconfig` talks to **tenant-a**.

---

## Step 1: Management cluster, cert-manager and MetalLB

```bash
kind create cluster --config manifests/kind-config.yaml
```

```bash
kubectl get nodes
```

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.2/cert-manager.yaml
```

```bash
kubectl -n cert-manager wait pod --all --for=condition=Ready --timeout=180s
```

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.16.1/config/manifests/metallb-frr-k8s.yaml
```

```bash
kubectl -n metallb-system wait pod --all --for=condition=Ready --timeout=180s
```

Check your kind network's IPv4 subnet. `manifests/metallb-pool.yaml` uses `172.18.255.200-172.18.255.250`; edit it if your subnet is not `172.18.0.0/16`.

```bash
docker network inspect kind | grep Subnet
```

```bash
kubectl apply -f manifests/metallb-pool.yaml
```

## Step 2: Install Kamaji

```bash
helm repo add clastix https://clastix.github.io/charts
```

```bash
helm repo update
```

```bash
helm upgrade --install kamaji clastix/kamaji --version 0.0.0+latest --namespace kamaji-system --create-namespace -f manifests/kamaji-values.yaml
```

```bash
kubectl -n kamaji-system get pods
```

Wait until the Kamaji controller and `kamaji-etcd` pods are Running.

## Step 3: Create the tenant control planes

```bash
kubectl create namespace tenants
```

```bash
kubectl apply -f manifests/tenant-a/tenant-control-plane.yaml
```

```bash
kubectl apply -f manifests/tenant-b/tenant-control-plane.yaml
```

Watch until both show `Ready` with an external IP (Ctrl+C to stop watching):

```bash
kubectl -n tenants get tcp -w
```

```bash
kubectl -n tenants get pods -o wide
```

Each tenant control plane is one pod with 4 containers: `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `konnectivity-server`.

Save a kubeconfig for each tenant:

```bash
kubectl -n tenants get secret tenant-a-admin-kubeconfig -o jsonpath='{.data.admin\.conf}' | base64 -d > tenant-a.kubeconfig
```

```bash
kubectl -n tenants get secret tenant-b-admin-kubeconfig -o jsonpath='{.data.admin\.conf}' | base64 -d > tenant-b.kubeconfig
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig cluster-info
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig cluster-info
```

## Step 4: Join a worker node to each tenant

The worker is a `kindest/node` container on the kind network, joined with `kubeadm`. Its version (v1.37.0) matches the tenant.

### tenant-a worker

```bash
docker run -d --name tenant-a-worker --hostname tenant-a-worker --network kind --privileged --security-opt seccomp=unconfined --security-opt apparmor=unconfined --tmpfs /tmp --tmpfs /run -v /var -v /lib/modules:/lib/modules:ro kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5
```

Wait about 15 seconds for systemd inside the container to start, then:

```bash
docker exec -i tenant-a-worker sh -c 'cat > /root/tenant-a.kubeconfig' < tenant-a.kubeconfig
```

```bash
docker exec tenant-a-worker kubeadm token create --print-join-command --kubeconfig /root/tenant-a.kubeconfig
```

Copy the `kubeadm join ...` line it prints and run it inside the worker, adding `--ignore-preflight-errors=all` at the end:

```bash
docker exec tenant-a-worker <PASTE THE kubeadm join ... LINE HERE> --ignore-preflight-errors=all
```

Download Calico once and set its pod CIDR to the tenant `podCidr` (10.244.0.0/16). Both tenants use this file:

```bash
curl -sLO https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/calico.yaml
```

```bash
sed -i 's|# - name: CALICO_IPV4POOL_CIDR|- name: CALICO_IPV4POOL_CIDR|; s|#   value: "192.168.0.0/16"|  value: "10.244.0.0/16"|' calico.yaml
```

```bash
grep -A1 "name: CALICO_IPV4POOL_CIDR" calico.yaml
```

Install Calico in the tenant (not the management cluster):

```bash
kubectl --kubeconfig tenant-a.kubeconfig apply -f calico.yaml
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig get nodes -w
```

Wait until `tenant-a-worker` is `Ready`.

### tenant-b worker

```bash
docker run -d --name tenant-b-worker --hostname tenant-b-worker --network kind --privileged --security-opt seccomp=unconfined --security-opt apparmor=unconfined --tmpfs /tmp --tmpfs /run -v /var -v /lib/modules:/lib/modules:ro kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5
```

```bash
docker exec -i tenant-b-worker sh -c 'cat > /root/tenant-b.kubeconfig' < tenant-b.kubeconfig
```

```bash
docker exec tenant-b-worker kubeadm token create --print-join-command --kubeconfig /root/tenant-b.kubeconfig
```

```bash
docker exec tenant-b-worker <PASTE THE kubeadm join ... LINE HERE> --ignore-preflight-errors=all
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig apply -f calico.yaml
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig get nodes -w
```

## Step 5: HAMi and a mock H100 in each tenant

Do **not** label the workers `gpu=on`; that starts HAMi's real NVIDIA device plugin, which fails without a driver.

```bash
helm repo add hami-charts https://project-hami.github.io/HAMi/
```

```bash
helm repo update
```

### tenant-a

```bash
helm install hami hami-charts/hami --version 2.11.1 -n kube-system -f manifests/hami-values.yaml --kubeconfig tenant-a.kubeconfig
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig -n kube-system rollout status deploy/hami-scheduler --timeout=300s
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig -n kube-system get configmap hami-scheduler-device
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig apply -f https://raw.githubusercontent.com/Project-HAMi/mock-device-plugin/8be1424ec2e953cf07b08d6cb4c46127da5d50ff/k8s-mock-rbac.yaml
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig apply -f https://raw.githubusercontent.com/Project-HAMi/mock-device-plugin/8be1424ec2e953cf07b08d6cb4c46127da5d50ff/k8s-mock-plugin.yaml
```

Simulate 1 × H100 80 GB (81,920 MB, 100 cores, split into up to 10 pods):

```bash
kubectl --kubeconfig tenant-a.kubeconfig patch node tenant-a-worker --subresource=status --type=json -p '[{"op":"add","path":"/status/capacity/nvidia.com~1gpu","value":"10"}]'
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig annotate node tenant-a-worker 'hami.io/node-nvidia-register=[{"id":"GPU-MOCK-A0","count":10,"devmem":81920,"devcore":100,"type":"NVIDIA-H100-80GB-HBM3","health":true,"numa":0,"mode":"hami-core"}]'
```

About 30 seconds later the node advertises the card:

```bash
kubectl --kubeconfig tenant-a.kubeconfig get node tenant-a-worker -o jsonpath='{.status.allocatable}' | jq
```

Expect `nvidia.com/gpu: 10`, `nvidia.com/gpumem: 81920`, `nvidia.com/gpucores: 100`.

### tenant-b

```bash
helm install hami hami-charts/hami --version 2.11.1 -n kube-system -f manifests/hami-values.yaml --kubeconfig tenant-b.kubeconfig
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig -n kube-system rollout status deploy/hami-scheduler --timeout=300s
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig -n kube-system get configmap hami-scheduler-device
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig apply -f https://raw.githubusercontent.com/Project-HAMi/mock-device-plugin/8be1424ec2e953cf07b08d6cb4c46127da5d50ff/k8s-mock-rbac.yaml
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig apply -f https://raw.githubusercontent.com/Project-HAMi/mock-device-plugin/8be1424ec2e953cf07b08d6cb4c46127da5d50ff/k8s-mock-plugin.yaml
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig patch node tenant-b-worker --subresource=status --type=json -p '[{"op":"add","path":"/status/capacity/nvidia.com~1gpu","value":"10"}]'
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig annotate node tenant-b-worker 'hami.io/node-nvidia-register=[{"id":"GPU-MOCK-B0","count":10,"devmem":81920,"devcore":100,"type":"NVIDIA-H100-80GB-HBM3","health":true,"numa":0,"mode":"hami-core"}]'
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig get node tenant-b-worker -o jsonpath='{.status.allocatable}' | jq
```

---

## Demo 1: three pods share one H100 (tenant-a)

Each pod asks for 20,000 MB and 30% of the card.

```bash
kubectl --kubeconfig tenant-a.kubeconfig apply -f manifests/tenant-a/gpu-share-1.yaml
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig get pod gpu-share-1 -o jsonpath='{.spec.schedulerName}'
```

Expect `hami-scheduler`: the tenant API server (in the management cluster) called HAMi's webhook (on the tenant worker) through the Konnectivity tunnel.

```bash
kubectl --kubeconfig tenant-a.kubeconfig describe pod gpu-share-1
```

Look for `hami.io/vgpu-devices-allocated: GPU-MOCK-A0,NVIDIA,20000,30` and the `BindingSucceed` event.

Wait about 10 seconds for HAMi's node lock to expire, then create the next pod. Repeat for the third.

```bash
kubectl --kubeconfig tenant-a.kubeconfig apply -f manifests/tenant-a/gpu-share-2.yaml
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig apply -f manifests/tenant-a/gpu-share-3.yaml
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig get pods -o wide
```

All three run on `tenant-a-worker`: 60,000 MB and 90% of one H100 in use.

## Demo 2: HAMi refuses to over-commit (tenant-a)

A fourth 30% pod would need 120 of 100 cores:

```bash
kubectl --kubeconfig tenant-a.kubeconfig apply -f manifests/tenant-a/gpu-share-4.yaml
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig describe pod gpu-share-4
```

It stays Pending with `CardInsufficientCore`.

A pod asking for 90,000 MB is bigger than the 81,920 MB card:

```bash
kubectl --kubeconfig tenant-a.kubeconfig apply -f manifests/tenant-a/gpu-mem-big.yaml
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig describe pod gpu-mem-big
```

It stays Pending with `CardInsufficientMemory`.

## Demo 3: tenants can't see each other

Run one GPU pod in tenant-b (40,000 MB, 50%):

```bash
kubectl --kubeconfig tenant-b.kubeconfig apply -f manifests/tenant-b/gpu-share-b1.yaml
```

Compare what each tenant's API server returns:

```bash
kubectl --kubeconfig tenant-a.kubeconfig get nodes
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig get nodes
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig get pods -A
```

```bash
kubectl --kubeconfig tenant-b.kubeconfig get pods -A
```

Each tenant sees only its own worker, its own GPU pods and its own H100. Both control planes run in the same management cluster:

```bash
kubectl -n tenants get tcp,pods
```

---

## If a GPU pod is stuck on "node lock contention"

HAMi locks a node while binding a GPU pod. On real GPUs the device plugin releases the lock; the mock plugin never does. `manifests/hami-values.yaml` makes the lock expire after 10 seconds (the default is 5 minutes). If a pod still sits Pending with `node lock contention`, release the lock by hand:

```bash
kubectl --kubeconfig tenant-a.kubeconfig annotate pod gpu-share-1 hami.io/bind-phase=success --overwrite
```

```bash
kubectl --kubeconfig tenant-a.kubeconfig annotate node tenant-a-worker hami.io/mutex.lock-
```

Use the name of the pod that was scheduled last, and `tenant-b` names for tenant-b.

## Clean up

```bash
docker rm -f tenant-a-worker
```

```bash
docker rm -f tenant-b-worker
```

```bash
kind delete cluster --name kamaji
```

```bash
rm -f tenant-a.kubeconfig tenant-b.kubeconfig calico.yaml
```
