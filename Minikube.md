## What is Minikube

Minikube quickly sets up a local Kubernetes cluster on macOS, Linux, and Windows.

---

## Cluster Management

**Start Cluster**  
```bash  
minikube start  
```

**Stop Cluster**  
```bash  
minikube stop  
```

**Pause Kubernetes without Impacting Applications**  
```bash  
minikube pause  
```

**Unpause a Paused Instance**  
```bash  
minikube unpause  
```

**Delete All Clusters**  
```bash  
minikube delete --all  
```

**Check Cluster Status**  
```bash  
minikube status  
```

**Restart Minikube**  
```bash  
minikube stop && minikube start  
```

**View Minikube Logs**  
```bash  
minikube logs  
```

---

## Configuration Management

**Change Default Memory Limit (Requires Restart)**  
```bash  
minikube config set memory 9001  
```

**Set Custom Kubernetes Version**  
```bash  
minikube start --kubernetes-version={version}  
```

**Create a Second Cluster with a Specific Kubernetes Version**  
```bash  
minikube start -p aged --kubernetes-version=v1.16.1  
```

**Access Minikube’s Docker Daemon**  
```bash  
eval $(minikube docker-env)  
```

**Set Custom CPUs**  
```bash  
minikube config set cpus {number-of-cpus}  
```

**Enable GPU Support**  
```bash  
minikube start --driver=docker --gpus=all  
```

---

## Addons Management

**Browse Addons Catalog**  
```bash  
minikube addons list  
```

**Enable an Addon**  
```bash  
minikube addons enable {addon-name}  
```

**Disable an Addon**  
```bash  
minikube addons disable {addon-name}  
```

**View Enabled Addons**  
```bash  
minikube addons list | grep enabled  
```

---

## Dashboard and Services

**Start Minikube Dashboard**  
```bash  
minikube dashboard  
```

**View Cluster IP and Port Information**  
```bash  
minikube service list  
```

**Access a Specific Service**  
```bash  
minikube service {service-name} -n {namespace}  
```

---

## Minikube Profiles

**Create a Minikube Profile**  
```bash  
minikube start -p {profile-name}  
```

**List All Minikube Profiles**  
```bash  
minikube profile list  
```

**Switch to a Specific Profile**  
```bash  
minikube profile {profile-name}  
```

**Delete a Specific Profile**  
```bash  
minikube delete -p {profile-name}  
```

**Show the Active Profile**  
```bash  
minikube profile  
```

---

## Miscellaneous

**SSH into the Minikube VM**  
```bash  
minikube ssh  
```

**Update Minikube**  
```bash  
minikube update-check  
```

**Test Connection to Kubernetes Cluster**  
```bash  
kubectl get nodes  
```

**Change Minikube Driver (Requires Restart)**  
```bash  
minikube start --driver={driver-name}  
```

**Access Kubernetes API Server Directly**  
```bash  
minikube kubectl -- get pods  
```

---

**Notes**: 

- Minikube on Windows does not support GPU functionality directly. However, running Minikube on WSL (Windows Subsystem for Linux) enables GPU support effectively.

---

## References

- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
