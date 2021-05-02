# Installation
## Kubernetes Cluster installation via kubeadm

* On the master node init the cluster using 192.169.0.0/16 as pod network
* If have Proxy include the ips of the local nodes inside the NO_PROXY variable and pass the env. to sudo
```
sudo -E kubeadm init --pod-network-cidr=192.168.0.0/16
```
* Execute the following post-initialization commands: 
```
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

* Install a SDN: Cilium 
```
kubectl create -f https://raw.githubusercontent.com/cilium/cilium/v1.9/install/kubernetes/quick-install.yaml
```
* Add a worker node (change the ip with the IP of the master node):
```
kubeadm join 10.62.33.8:6443 --token yu73rf.5mlryvi9s2xb4cyx \
    --discovery-token-ca-cert-hash sha256:13f259538a306d76c6251ea9c891b3dc42b7e0af6164dcadfc187f41ba8ebab8
```
## Dashboard Installation

* Install kubernetes dashboard for monitoring
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0/aio/deploy/recommended.yaml
```
* Install admin user for the dashboard get a secret key to login
```
kubectl create serviceaccount dashboard-admin-sa
kubectl create clusterrolebinding dashboard-admin-sa --clusterrole=cluster-admin --serviceaccount=default:dashboard-admin-sa
kubectl get secrets 
```
Output:
```
NAME                             TYPE                                  DATA   AGE
dashboard-admin-sa-token-l5xn2   kubernetes.io/service-account-token   3      66s
default-token-mrsd7              kubernetes.io/service-account-token   3      44h
```
* Get the key to use for the dashboard 
```
kubectl describe secret dashboard-admin-sa-token-l5xn2
```
* Start the kubernetes proxy on the master node using a ssh tunnel on port 8001
```
ssh -L 8001:localhost:8001 atanas@10.62.33.8
kubectl proxy
```
* Access the Dashboard site via http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login
* Nvidia Plugin installation: 
```
kubectl create -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.9.0/nvidia-device-plugin.yml
```
## Dynamic Storage Configuration

### VIA NFS

We rely on dynamic provisioning using NFS Storage Provider. To install NFS client provisioner use the following command:

There is an issue with kubernetes 1.20 and SelfLinks which have to be disabled!

Current workaround is to edit /etc/kubernetes/manifests/kube-apiserver.yaml

Under here:
```
spec:
  containers:
  - command:
    - kube-apiserver
Add this line:
- --feature-gates=RemoveSelfLink=false
```
Then do this:
```
kubectl apply -f /etc/kubernetes/manifests/kube-apiserver.yaml
```

```
sudo -E helm install --set nfs.server=my-nfs-server --set nfs.path=my-mount-path stable/nfs-client-provisioner --generate-name --set storageClass.defaultClass=true
```
my-nfs-server holds the ip of the nfd server and my-mount-path the target path to be mounted

## Logging
Create a namespace for logging
```
kubectl create namespace logging
```
Install EFL using helm3:
``` 
sudo -E helm install   elasticsearch elastic/elasticsearch -n logging
cd <valserv-repo>/kube/logging/logstash
sudo -E helm install logstash. --namespace logging
cd <valserv-repo>/kube/logging/filebeat
sudo -E helm install filebeat . --namespace logging
sudo -E helm upgrade --install kibana elastic/kibana -n logging

```
## Useful Kubernetes Commands

```
kubectl get pods --all-namespaces -o wide : list all pods on the cluster
kubectl get storageclass : list all storage classes on the cluster

```
