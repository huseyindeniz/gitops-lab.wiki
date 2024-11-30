## Local setup notes (TODO: update notes to reflect latest version)

There are 2 clusters called local-cluster and wsl-cluster.

wsl-cluster will be used for ai/ml workloads. local-cluster doesn't support gpu.

applications on wsl-cluster will be managed by argocd which is installed on local-cluster.

wsl-cluster is the external cluster in argocd.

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

### Step 2: Create wsl-cluster (cluster will be created via WSL minikube)

Run the following in WSL console

```bash
cd /scripts/wsl
./start-minikube.sh
```

And run the following for start yakd dashboard for wsl cluster. (I couldn't make minikube dashboard works at the same time in local-cluster and wsl-cluster. yakd dashboard is an alternate dashboard and works in this setup)


```bash
minikube service yakd-dashboard -n yakd-dashboard -p wsl-cluster'
```

### Step 3: terraform on WSL cluster

Run the following in WSL console

```bash
cd /terraform/wsl
terraform init
terraform apply
```

```bash
cd /scripts/wsl
./stop-minikube.sh
```

### Step 2: Create local-cluster (cluster will be created via windows minikube)

Run the following for creating the local-cluster in windows ps

```bash
cd /scripts/wsl
./start-minikube.sh
```

And run the following for install apps.

```bash
cd /terraform/local
terraform init
terraform apply
```



You can run the following for starting tunnel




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

how to get wsl-cluster ca.pem file content

```bash
openssl s_client -connect wsl_cluster_network_ip:8443 -showcerts
```