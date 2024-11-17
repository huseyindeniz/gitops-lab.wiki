## Local setup notes

TODO: update this page to reflect real local setup including WSL version.

### Step 1

Create a k8s cluster with 3 nodes (3cpus/4GB memory each)

```bash
minikube start --nodes 3 --cpus 2 --memory 4096
```

### Step 2

Enable addons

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