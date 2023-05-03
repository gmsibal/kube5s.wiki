I will be implementing also [Kelsey Hightower K8S The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) to understand the rudiments of each components. 

* [kubernetes](https://github.com/kubernetes/kubernetes) v1.21.0
* [containerd](https://github.com/containerd/containerd) v1.4.4
* [coredns](https://github.com/coredns/coredns) v1.8.3
* [cni](https://github.com/containernetworking/cni) v0.9.1
* [etcd](https://github.com/etcd-io/etcd) v3.4.15
# Nodes and Bootstraps IPS
* Controller
> 192.168.56.11
> 192.168.56.12 
* Worker
> 192.168.56.21
> 192.168.56.22
* CP bootstrap
> -hostname=10.32.0.1
*external IP
> 10.0.2.15/24


***


# Provisioning the Certifcates
- -csr.json = user input json
- .csr = request
- -key.pem = private keys
- -.pem = public keys
## Certificate Authority
>  ca-config.json (not used to create ca.pem)
>  ca-csr.json (used to create ca.pem)
>  ca-key.pem
>  ca.pem
## Client and Server Certificates
### The Admin Client Certificate
- client certificate for Kubernetes admin user
>  admin-key.pem
>  admin.pem
### The Kubelet Client Certificates 
- certificate for each Kubernetes worker node that meets the Node Authorizer requirements, notice the CN system:node:<nodeName>
> worker1-key.pem
> worker1.pem
> worker2-key.pem
> worker2.pem
###  The Controller Manager Client Certificate
- kube-controller-manager client certificate and private key
> kube-controller-manager-key.pem  kube-controller-manager.pem
### The Kube Proxy Client Certificate
- kube-proxy client certificate and private key
> kube-proxy-key.pem  kube-proxy.pem
###  The Scheduler Client Certificate
- kube-scheduler client certificate and private key
> kube-scheduler-key.pem  kube-scheduler.pem
###  The Kubernetes API Server Certificate
- the kubeapi server certificate and private key
- generated from from cfssl gencert -ca=ca.pem -ca-key=ca-key.pem -config=ca-config.json -profile=kubernetes -hostname=${KUBERNETES_HOSTNAMES},`10.32.0.1`,192.168.56.11,192.168.56.12,192.168.56.13,127.0.0.1,10.0.2.15 kubernetes-csr.json | cfssljson -bare kubernetes
> kubernetes-key.pem  kubernetes.pem
###  The Service Account Key Pair
- kcm leverages a key pair to generate and sign service account tokens
>service-account-key.pem  service-account.pem
### Distribute the keys
- The `kube-proxy`, `kube-controller-manager`, `kube-scheduler`, and `kubelet` client certificates will be used to generate client authentication configuration files
### Controller instances (kube-api)
>  ca.pem ca-key.pem kubernetes-key.pem kubernetes.pem service-account-key.pem service-account.pem
### Worker Instances (kubelets per node) and ca public key
>  ca.pem work worker1.pem worker1-key.pem worker2-key.pem worker2.pem

***

***

# Generating Kubernetes Configuration Files (kubeconfigs)
- notice that setting the **set-cluster** uses `ca.pem` and then setting the **set-credentials** uses `client cert and key` per service per config files
1. kubectl config set-cluster
2. kubectl config set-credentials
3. kubectl config set-context
4. kubectl config use-context 
##  Kubelet configs
- for Kubeets the client certificate matching the Kubelet's node name must be used, this uses the `kube-api ip`
> worker1.kubeconfig
##  Kube Proxy configs
- kubeconfig file for the kube-proxy service, this uses the `kube-api ip`
> kube-proxy.kubeconfig
##  Kube Controller Manager configs
- kubeconfig file for the kube-controller-manager service, note this uses the `loopback`
> kube-controller-manager.kubeconfig
##  Kube Scheduler configs
-  kubeconfig file for the kube-scheduler service, note this uses the `loopback`
> kube-scheduler.kubeconfig
## Admin User config
-  kubeconfig file for the admin user
> admin.kubeconfig
## Distribute the keys
- appropriate `kubelet`and `kube-proxy` kubeconfig files to each worker instance
- appropriate kube-controller-manager and kube-scheduler kubeconfig files to each controller instance

***

***
# Data Encryption config and key
- generate an encryption key and an encryption config) suitable for encrypting Kubernetes Secrets
## Encrpytion key
- generate an encryption key `head -c 32 /dev/urandom | base64`
## Encryption config file 
- the encryption-config.yaml encryption config file
> encryption-config.yaml
## Distribute the keys
- copy encryption-config.yaml encryption config file to each controller  


***

***
# Bootstrapping the ETCD cluster
* Download and Install the etcd binaries
* Configure the etcd Server
* Start the etcd Server
* Verification 
> ETCDCTL_API=3 etcdctl member list --endpoints=https://127.0.0.1:2379 --cacert=/etc/etcd/ca.pem --cert=/etc/etcd/kubernetes.pem --key=/etc/etcd/kubernetes-key.pem


***

***
# Bootstrapping the Kubernetes Control Plane
* Create folders
* Download and Install the Kubernetes Controller Binaries
> kube-apiserver kube-controller-manager kube-scheduler kubectl 
> sudo mv to /usr/local/bin

## Configure the Kubernetes API Server
> move `ca.pem` `ca-key.pem` `kubernetes-key.pem` `kubernetes.pem` `service-account-key.pem` `service-account.pem` `encryption-config.yaml` to /var/lib/kubernetes/
> create the kube-apiserver.service

## Configure the Kubernetes Controller Manager
> move `kube-controller-manager.kubeconfig` to /var/lib/kubernetes/
> create the kube-controller-manager.service

## Configure the Kubernetes Scheduler
> move `kube-scheduler.kubeconfig` to /var/lib/kubernetes/
> create kube-scheduler.yaml
> create the kube-controller-manager.service

## Start the 3 Controller Services
> sudo systemctl daemon-reload
> sudo systemctl enable kube-apiserver kube-controller-manager kube-scheduler
> sudo systemctl start kube-apiserver kube-controller-manager kube-scheduler

## Enable HTTP Health Checks

> curl -H "Host: kubernetes.default.svc.cluster.local" -i http://127.0.0.1/healthz


***
# RBAC for kubernetes authorization