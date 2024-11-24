## Local setup notes

### Step 1: Set the following domains on windows hosts file

```
127.0.0.1 argocd.wsl
127.0.0.1 argoworkflows.wsl
127.0.0.1 prometheus.wsl
127.0.0.1 grafana.wsl
127.0.0.1 wf-prod-bg.local
127.0.0.1 preview-wf-prod-bg.local
127.0.0.1 wf-prod-canary.local
127.0.0.1 wf-stag-1.local
127.0.0.1 wf-stag-2.local
```

### Step 2: Create the WSL Cluster

Run the following in WSL console

```bash
cd /scripts/wsl
./start-minikube.sh
```

### Step 3: terraform on WSL cluster

Run the following in WSL console

```bash
cd /terraform/wsl
terraform init
terraform apply
```

This will install Argo CD, Argo Rollouts, Argo Workflows, Flux, Prometheus, Grafana

To obtain Argo CD admin password, run the following in WSL console

```bash
terraform output argo_cd_wsl_admin_password
```

To access these applications, run the following in WSL console

```bash
minikube tunnel -p wsl-cluster
```

- Argo CD URL: http://argocd.wsl
- Argo Workflows URL: http://argoworkflows.wsl
- Prometheus URL: http://prometheus.wsl
- Grafana URL: http://grafana.wsl

Run the following for stopping the cluster (stop the tunnel if it's running)

```bash
cd /scripts/wsl
./stop-minikube.sh
```

TODO: update the following steps to reflect real local setup

### Step 2: Local Cluster (Windows)

Create a k8s cluster

```bash
minikube addons enable ingress
minikube addons enable metrics-server
minikube addons enable dashboard
```

### Step 3

Start a tunnel (requests to localhost will be redirected to minikube)

```bash
minikube tunnel
```

### Step 4

```bash
terraform init
terraform apply
```

argo cd should be avaliable http://argocd.local
and "admin" password could be retrieved by running

```bash
terraform output argo_cd_local_admin_password
```

### Step 5

persistance volume folders:

/tmp/hostpath-provisioner
/var/lib/minikube/hostpath-provisioner

...

### Enabling VPA

if you are using Windows, run the following in WSL

```bash
git clone https://github.com/kubernetes/autoscaler.git
cd ./autoscaler/vertical-pod-autoscaler/
./hack/vpa-up.sh
```

verify installation

```bash
kubectl get pods -n kube-system | grep vpa
kubectl get crds | grep verticalpodautoscaler
```

uninstall

```bash
./hack/vpa-down.sh
```

shrink vms on windows

```ps
Optimize-VHD -Path .\ext4.vhdx -Mode full 
```