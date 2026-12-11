# Workshop: Multi-Tenant GPU Kubernetes with Kamaji and HAMi

Two isolated tenant clusters, each with its own etcd and one simulated **NVIDIA H100 80 GB**, sharing GPUs in slices through HAMi. Everything runs on one machine with kind; no real GPU is needed.

Based on the blog post: https://anishbista.org/blog/multi-tenant-gpu-kubernetes-on-a-laptop-kamaji-hami/

Each step below is **one block**: copy the whole block and paste it into your terminal. Every block waits for its own resources, so when it returns, move to the next step.

## Before you start

- Linux host with Docker, 4 CPU cores, 8 GB of free RAM, 20 GB of disk
- `kind` v0.33.0, `kubectl`, `helm`, `jq`
- **macOS:** works too, with Docker Desktop. Follow the same steps, plus [Step 4b](#step-4b-macos-only-reach-the-tenant-api-servers-through-localhost) after Step 4.

```bash
git clone https://github.com/anishbista60/kamaji-hami-workshop.git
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
| HAMi | chart 2.11.1 |
| GPUs | HAMi mock device plugin, 1 × H100 80 GB per tenant |

## What's in this folder

```text
manifests/
├── kind-config.yaml        management cluster (kindest/node v1.37.0, pinned digest)
├── metallb-pool.yaml       LoadBalancer IP range for tenant API servers
├── kamaji-values.yaml      pins the Kamaji image, turns off the shared etcd
├── hami-values.yaml        node lock expires after 10s (lab only)
├── tenant-a/               etcd values + TenantControlPlane + GPU test pods
└── tenant-b/               etcd values + TenantControlPlane + GPU test pod
```

Upstream components (cert-manager, MetalLB, Calico, Kamaji, HAMi, the mock device plugin) are installed from their release URLs and Helm repos.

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
helm repo add hami-charts https://project-hami.github.io/HAMi/
helm repo update

helm upgrade --install kamaji clastix/kamaji --version 0.0.0+latest \
  --namespace kamaji-system --create-namespace -f manifests/kamaji-values.yaml --wait --timeout 10m

kubectl -n kamaji-system get pods
```

## Step 2b: One etcd per tenant

Kamaji normally ships one etcd that all tenants share (the `default` DataStore). Here it is turned off in `manifests/kamaji-values.yaml`; instead each tenant gets its own single-member etcd. Each install registers a DataStore (`etcd-tenant-a`, `etcd-tenant-b`), and each TenantControlPlane points at its own DataStore with `spec.dataStore`.

```bash
helm upgrade --install etcd-tenant-a clastix/kamaji-etcd --version 0.19.0 \
  --namespace kamaji-system -f manifests/tenant-a/etcd-values.yaml --wait --timeout 10m
helm upgrade --install etcd-tenant-b clastix/kamaji-etcd --version 0.19.0 \
  --namespace kamaji-system -f manifests/tenant-b/etcd-values.yaml --wait --timeout 10m

kubectl get datastores
kubectl -n kamaji-system get pods -l application=kamaji-etcd
```

You should see two DataStores and two etcd pods (`etcd-tenant-a-0`, `etcd-tenant-b-0`).

## Step 3: Create the tenant control planes

```bash
kubectl create namespace tenants
kubectl apply -f manifests/tenant-a/tenant-control-plane.yaml
kubectl apply -f manifests/tenant-b/tenant-control-plane.yaml

kubectl -n tenants wait tcp/tenant-a --for=jsonpath='{.status.kubernetesResources.version.status}'=Ready --timeout=600s
kubectl -n tenants wait tcp/tenant-b --for=jsonpath='{.status.kubernetesResources.version.status}'=Ready --timeout=600s

kubectl -n tenants get secret tenant-a-admin-kubeconfig -o jsonpath='{.data.admin\.conf}' | base64 -d > tenant-a.kubeconfig
kubectl -n tenants get secret tenant-b-admin-kubeconfig -o jsonpath='{.data.admin\.conf}' | base64 -d > tenant-b.kubeconfig

kubectl -n tenants get tcp
kubectl -n tenants get pods -o wide
kubectl -n tenants get tcp -o custom-columns=NAME:.metadata.name,DATASTORE:.status.storage.dataStoreName
```

Each tenant control plane is one pod with 4 containers: `kube-apiserver`, `kube-scheduler`, `kube-controller-manager` and `konnectivity-server`. Its API server is exposed on a MetalLB IP. The last command shows each tenant using its own DataStore.

## Step 4: Start the two worker containers

Each worker is a `kindest/node` container on the kind network, joined to its tenant with `kubeadm`. Its version (v1.37.0) matches the tenant.

```bash
docker run -d --name tenant-a-worker --hostname tenant-a-worker --network kind --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  --tmpfs /tmp --tmpfs /run -v /var -v /lib/modules:/lib/modules:ro \
  kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5

docker run -d --name tenant-b-worker --hostname tenant-b-worker --network kind --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  --tmpfs /tmp --tmpfs /run -v /var -v /lib/modules:/lib/modules:ro \
  kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5

sleep 20
docker exec -i tenant-a-worker sh -c 'cat > /root/tenant.kubeconfig' < tenant-a.kubeconfig
docker exec -i tenant-b-worker sh -c 'cat > /root/tenant.kubeconfig' < tenant-b.kubeconfig
```

## Step 4b (macOS only): reach the tenant API servers through localhost

**On Linux, skip this step.**

The tenant kubeconfigs point at MetalLB IPs (`172.18.255.200`, `172.18.255.201`) on the `kind` Docker network. On macOS, Docker runs inside a VM and the Mac has no route to that network, so `kubectl --kubeconfig tenant-a.kubeconfig` just times out. The fix: forward each tenant API server to localhost through the management cluster, and point your local kubeconfigs at `127.0.0.1`.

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

docker exec tenant-a-worker grep server /root/tenant.kubeconfig
docker exec tenant-b-worker grep server /root/tenant.kubeconfig
kubectl --kubeconfig tenant-a.kubeconfig get ns
kubectl --kubeconfig tenant-b.kubeconfig get ns
```

- The workers must keep the MetalLB IP: they can reach it because they sit on the `kind` network, and inside a worker `127.0.0.1` is the worker itself. The two `grep` lines should print `https://172.18.255.200:6443` and `https://172.18.255.201:6443`. If a worker shows `127.0.0.1`, `kubeadm token create` in Step 5 or 6 hangs; this happens if you rerun Step 4 after this step, because Step 4 copies your (now localhost) local file. To fix it, just run this block again: it copies the workers' kubeconfig from the secret, not from your local file.
- The tenant API server certificate already lists `127.0.0.1`, so TLS keeps working.
- The port-forwards run in the background of this terminal. If you open a new terminal, or tenant `kubectl` commands fail with `connection refused`, start them again:

```bash
pkill -f 'port-forward svc/tenant-'
kubectl -n tenants port-forward svc/tenant-a 16443:6443 > /dev/null 2>&1 &
kubectl -n tenants port-forward svc/tenant-b 26443:6443 > /dev/null 2>&1 &
```

- In Steps 5 and 6, kube-proxy may restart a few times on macOS with `could not set conntrack parameters ... nf_conntrack_max: permission denied` (Docker Desktop's VM doesn't let it change that setting). It settles on its own once it finds the value already high enough, and Calico follows; the `wait node ... --timeout=300s` line covers this. To watch it on the worker: `docker exec tenant-a-worker crictl ps -a --name kube-proxy`.

## Step 5: Join tenant-a's worker and install Calico

```bash
JOIN_A=$(docker exec tenant-a-worker kubeadm token create --print-join-command --kubeconfig /root/tenant.kubeconfig)
echo "$JOIN_A"
docker exec tenant-a-worker bash -c "$JOIN_A --ignore-preflight-errors=all"

kubectl --kubeconfig tenant-a.kubeconfig apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/calico.yaml
kubectl --kubeconfig tenant-a.kubeconfig wait node --all --for=condition=Ready --timeout=300s
kubectl --kubeconfig tenant-a.kubeconfig get nodes -o wide
kubectl --kubeconfig tenant-a.kubeconfig get ippools.crd.projectcalico.org -o jsonpath='{.items[*].spec.cidr}{"\n"}'
```

Calico is installed in the tenant, not the management cluster. It reads the pod range from the tenant's `kubeadm-config` ConfigMap, which Kamaji fills from the TenantControlPlane `podCidr`, so the last command should print `10.244.0.0/16`. If it prints `192.168.0.0/16`, Calico did not pick up the tenant range.

## Step 6: Join tenant-b's worker and install Calico

```bash
JOIN_B=$(docker exec tenant-b-worker kubeadm token create --print-join-command --kubeconfig /root/tenant.kubeconfig)
echo "$JOIN_B"
docker exec tenant-b-worker bash -c "$JOIN_B --ignore-preflight-errors=all"

kubectl --kubeconfig tenant-b.kubeconfig apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/calico.yaml
kubectl --kubeconfig tenant-b.kubeconfig wait node --all --for=condition=Ready --timeout=300s
kubectl --kubeconfig tenant-b.kubeconfig get nodes -o wide
kubectl --kubeconfig tenant-b.kubeconfig get ippools.crd.projectcalico.org -o jsonpath='{.items[*].spec.cidr}{"\n"}'
```

## Step 7: HAMi and a mock H100 in tenant-a

Do **not** label the workers `gpu=on`; that starts HAMi's real NVIDIA device plugin, which fails without a driver.

```bash
export KUBECONFIG=$PWD/tenant-a.kubeconfig

helm install hami hami-charts/hami --version 2.11.1 -n kube-system -f manifests/hami-values.yaml
kubectl -n kube-system rollout status deploy/hami-scheduler --timeout=300s
kubectl -n kube-system get configmap hami-scheduler-device

kubectl apply -f https://raw.githubusercontent.com/Project-HAMi/mock-device-plugin/8be1424ec2e953cf07b08d6cb4c46127da5d50ff/k8s-mock-rbac.yaml
kubectl apply -f https://raw.githubusercontent.com/Project-HAMi/mock-device-plugin/8be1424ec2e953cf07b08d6cb4c46127da5d50ff/k8s-mock-plugin.yaml

kubectl patch node tenant-a-worker --subresource=status --type=json \
  -p '[{"op":"add","path":"/status/capacity/nvidia.com~1gpu","value":"10"}]'
kubectl annotate node tenant-a-worker \
  'hami.io/node-nvidia-register=[{"id":"GPU-MOCK-A0","count":10,"devmem":81920,"devcore":100,"type":"NVIDIA-H100-80GB-HBM3","health":true,"numa":0,"mode":"hami-core"}]'

sleep 30
kubectl get node tenant-a-worker -o jsonpath='{.status.allocatable}' | jq

unset KUBECONFIG
```

Expect `nvidia.com/gpu: 10`, `nvidia.com/gpumem: 81920` and `nvidia.com/gpucores: 100`: one H100 80 GB that up to 10 pods can share.

## Step 8: HAMi and a mock H100 in tenant-b

```bash
export KUBECONFIG=$PWD/tenant-b.kubeconfig

helm install hami hami-charts/hami --version 2.11.1 -n kube-system -f manifests/hami-values.yaml
kubectl -n kube-system rollout status deploy/hami-scheduler --timeout=300s
kubectl -n kube-system get configmap hami-scheduler-device

kubectl apply -f https://raw.githubusercontent.com/Project-HAMi/mock-device-plugin/8be1424ec2e953cf07b08d6cb4c46127da5d50ff/k8s-mock-rbac.yaml
kubectl apply -f https://raw.githubusercontent.com/Project-HAMi/mock-device-plugin/8be1424ec2e953cf07b08d6cb4c46127da5d50ff/k8s-mock-plugin.yaml

kubectl patch node tenant-b-worker --subresource=status --type=json \
  -p '[{"op":"add","path":"/status/capacity/nvidia.com~1gpu","value":"10"}]'
kubectl annotate node tenant-b-worker \
  'hami.io/node-nvidia-register=[{"id":"GPU-MOCK-B0","count":10,"devmem":81920,"devcore":100,"type":"NVIDIA-H100-80GB-HBM3","health":true,"numa":0,"mode":"hami-core"}]'

sleep 30
kubectl get node tenant-b-worker -o jsonpath='{.status.allocatable}' | jq

unset KUBECONFIG
```

---

## Demo 1: the problem, one pod takes the whole GPU (tenant-a)

First, ask for the GPU the usual way: `nvidia.com/gpu: 1` with no memory or core amount. Each pod gets the entire H100 (all 81,920 MB and 100% of the cores), even if it needs only a little of it.

```bash
export KUBECONFIG=$PWD/tenant-a.kubeconfig

kubectl apply -f manifests/tenant-a/gpu-whole-1.yaml
kubectl wait pod/gpu-whole-1 --for=condition=Ready --timeout=120s
sleep 10
kubectl apply -f manifests/tenant-a/gpu-whole-2.yaml
sleep 15

kubectl get pods -o wide
kubectl describe pod gpu-whole-1 | grep -E 'vgpu-devices-allocated'
kubectl describe pod gpu-whole-2 | sed -n '/Events/,$p'
```

What to point out:

- `gpu-whole-1` is Running and holds the whole card: `hami.io/vgpu-devices-allocated: GPU-MOCK-A0,NVIDIA,81920,100`.
- `gpu-whole-2` stays Pending. The node has one H100 and it is already fully taken, so HAMi reports the card as out of memory or cores (for example `CardInsufficientMemory`).
- This is the problem: one GPU, one pod, no matter how little of it the pod uses. Demo 2 fixes it by asking for slices.

Remove both pods before the next demo:

```bash
kubectl delete pod gpu-whole-1 gpu-whole-2 --wait
sleep 10
```

## Demo 2: three pods share one H100 (tenant-a)

Now the fix: each pod asks for a slice, 20,000 MB and 30% of the card, instead of the whole GPU. The `sleep 10` lets HAMi's node lock expire between pods.

```bash
export KUBECONFIG=$PWD/tenant-a.kubeconfig

kubectl apply -f manifests/tenant-a/gpu-share-1.yaml
kubectl wait pod/gpu-share-1 --for=condition=Ready --timeout=120s
sleep 10
kubectl apply -f manifests/tenant-a/gpu-share-2.yaml
kubectl wait pod/gpu-share-2 --for=condition=Ready --timeout=120s
sleep 10
kubectl apply -f manifests/tenant-a/gpu-share-3.yaml
kubectl wait pod/gpu-share-3 --for=condition=Ready --timeout=120s

kubectl get pods -o wide
kubectl get pod gpu-share-1 -o jsonpath='{.spec.schedulerName}{"\n"}'
kubectl describe pod gpu-share-1 | grep -E 'vgpu-devices-allocated|vgpu-node|BindingSucceed'
```

What to point out:

- All three pods run on `tenant-a-worker`: 60,000 MB and 90% of one H100 in use.
- `schedulerName` is `hami-scheduler`. The tenant API server runs in the management cluster, but HAMi's webhook runs on the tenant worker, so this proves the call went through Kamaji's Konnectivity tunnel.
- `hami.io/vgpu-devices-allocated: GPU-MOCK-A0,NVIDIA,20000,30` shows the slice HAMi gave the pod.

## Demo 3: HAMi refuses to over-commit (tenant-a)

```bash
sleep 10
kubectl apply -f manifests/tenant-a/gpu-share-4.yaml
sleep 10
kubectl apply -f manifests/tenant-a/gpu-mem-big.yaml
sleep 15

kubectl get pods
kubectl describe pod gpu-share-4 | sed -n '/Events/,$p'
kubectl describe pod gpu-mem-big | sed -n '/Events/,$p'
```

- `gpu-share-4` would need 120 of 100 cores: it stays Pending with `CardInsufficientCore`.
- `gpu-mem-big` asks for 90,000 MB on an 81,920 MB card: it stays Pending with `CardInsufficientMemory`.

## Demo 4: tenants can't see each other

```bash
unset KUBECONFIG

kubectl --kubeconfig tenant-b.kubeconfig apply -f manifests/tenant-b/gpu-share-b1.yaml
kubectl --kubeconfig tenant-b.kubeconfig wait pod/gpu-share-b1 --for=condition=Ready --timeout=120s

echo "===== tenant-a ====="
kubectl --kubeconfig tenant-a.kubeconfig get nodes
kubectl --kubeconfig tenant-a.kubeconfig get pods

echo "===== tenant-b ====="
kubectl --kubeconfig tenant-b.kubeconfig get nodes
kubectl --kubeconfig tenant-b.kubeconfig get pods

echo "===== management cluster ====="
kubectl -n tenants get tcp,pods
kubectl -n kamaji-system get pods -l application=kamaji-etcd
```

Each tenant sees only its own worker, its own GPU pods and its own H100, while both control planes run side by side in the management cluster. Each one also keeps its state in its own etcd, so neither tenant's data shares a store with the other's.

---

## If a GPU pod is stuck on "node lock contention"

HAMi locks a node while binding a GPU pod. On real GPUs the device plugin releases the lock; the mock plugin never does. `manifests/hami-values.yaml` makes the lock expire after 10 seconds (the default is 5 minutes). If a pod still sits Pending with `node lock contention`, release the lock by hand. Use the pod that was scheduled last, and the matching tenant:

```bash
kubectl --kubeconfig tenant-a.kubeconfig annotate pod gpu-share-1 hami.io/bind-phase=success --overwrite
kubectl --kubeconfig tenant-a.kubeconfig annotate node tenant-a-worker hami.io/mutex.lock-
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
