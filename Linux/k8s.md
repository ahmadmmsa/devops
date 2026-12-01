# Kubernetes (kubeadm)

Bare-metal kubeadm cluster on Ubuntu: kubectl day-to-day, install, control plane and join, Calico CNI, MetalLB, NGINX ingress, and NFS-backed storage. Image build/push workflows live in [k8s-CI-CD](k8s-CI-CD.md).

- [Kubectl](#kubectl)
- [Installation](#installation)
- [Initialize control plane](#initialize-control-plane)
- [Control plane join command](#control-plane-join-command)
- [Installing a CNI](#installing-a-cni)
- [Production controllers & APIs](#production-controllers--apis)
  - [Metrics Server](#metrics-server)
  - [Load balancer (MetalLB)](#bare-metal-load-balancer-metallb)
  - [NGINX Ingress](#nginx-ingress-controller)
- [NFS](#nfs)
  - [NFS CSI driver](#nfs-csi-driver)
  - [Dynamic provisioner nfs-csi](#dynamic-provisioner-nfs-csi)
  - [Static provisioning](#static-provisioning)
- [Calico: bad or conflicting IP pool](#calico-bad-or-conflicting-ip-pool)
- [Creating a local registry](k8s-CI-CD.md#private-registry-workflow)
- [Docker Hub](k8s-CI-CD.md#docker-hub-workflow)

## Kubectl

Exec into the pod
```bash
kubectl exec -it <your-odoo-pod-name> -- /bin/bash
```

### Apply

```bash
#Apply all manifests in folder
kubectl apply -f k8s/
# Apply all in subfolders
kubectl apply -f k8s/ -R
# Single apply
kubectl apply -f k8s/frontend-deployment.yaml
# Dry Run Check for syntax errors
kubectl apply -f . --dry-run=client 
# difference: use before apply
kubectl diff -f . 
```

### Get

```bash
kubectl get sc
kubectl get svc
kubectl get all
kubectl get pods
kubectl get pods --show-labels
# detailed Listing (IPs and Nodes)
kubectl get pods -o wide
# in YAML format
kubectl get pods -o yaml
# in JSON format
kubectl get pods -o json
```

```bash
kubectl get pods -A               # scans every single namespace in the cluster
kubectl get pods -w               # Keeps the session open and waits for changes
kubectl get pods -l app=backend   # Filters the list based on labels.
kubectl get pods -L app,env       # Label Columns. -L
```
```bash
kubectl get pvc odoo-filestore-pvc -o jsonpath='{.spec.volumeName}'
```

```bash
kubectl get pods -A -l app=my-web-app -o wide -w
#  Look in all namespaces (-A) 
#  With the label app=my-web-app (-l)
#  Show IPs and Nodes (-o wide)
#  Keep the screen updated as things change (-w)
```

### Describe
```bash
# check if Pod is failing, crashing, or won't start
kubectl describe pod <pod-name>
kubectl describe pod <pod-name> | grep -i Events -A 10
```

### Label
```bash
# Add label with role worker
kubectl label node kube-2 node-role.kubernetes.io/worker=worker
# Change label name
kubectl label pods -l app=old-name app=my-project --overwrite
```

### Delete


```bash
# force Kubernetes to recreate the Pods.
kubectl delete pods --all
kubectl delete pods --all --force --grace-period=0
# keep ConfigMaps, Secrets, Ingresses, (PVCs)
kubectl delete all --all
# stop and remove ALL (nuke’em)
kubectl delete deployments --all

kubectl delete deployments --all -n deployment-namespace
kubectl delete all --all -n deployment-namespace

# Find & delete with label app=my-project
kubectl delete -l app=my-project.
# Wipe Entire Namespace
kubectl delete ns <namespace_name>

# forve remove a pvc
kubectl delete pvc odoo-filestore-pvc --grace-period=0 --force
# remove all Presestance Volume Claims
kubectl delete pvc --all

# remove all storageclasses
kubectl delete sc --all
```
### Rollout

```bash
kubectl rollout restart deploy/odoo
kubectl rollout history deploy/odoo     # list revisions
kubectl rollout undo deploy/odoo        # roll back to 6f9dc7474 if a deploy breaks
```

## Installation

- Disable Swap
- add kernel modules
- configuration to start on bootup
- apply the settings &  filter the bridge traffic

example structure:
- 192.168.8.111 kube-1
- 192.168.8.112 kube-2

```bash
nano /etc/hosts
```

```bash
swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab
free -h
```

```bash
modprobe overlay
modprobe br_netfilter
```

```bash
cat <<EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

```bash
cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
```
```bash
sysctl --system
```

- Install container runtime
- Generate Default Config
- Enable SystemdCgroup

```bash
apt update
apt install -y containerd
```

```bash
mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
```

```bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
```

```bash
systemctl restart containerd
systemctl enable containerd
```

<br>

Install Kubernetes packages
- check version [kubernetes.io/releases](https://kubernetes.io/releases/)
```bash
apt update
apt install -y apt-transport-https ca-certificates curl gpg
```

```bash
mkdir -p /etc/apt/keyrings
```


```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | tee /etc/apt/sources.list.d/kubernetes.list
```

```bash
apt update
apt install -y kubelet kubeadm kubectl
```
 ```bash
apt-mark hold kubelet kubeadm kubectl
```
 
<br><br>

## Initialize control plane

```bash
kubeadm init --apiserver-advertise-address=192.168.8.100 --pod-network-cidr=10.10.0.0/16
```
> other flags --node-name k8s-control --kubernetes-version 1.30

 
Configure kubectl access

```bash
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
```
 
 <br>

## Control plane join command
```bash
kubeadm token create --print-join-command
```
>Copy returned command and run on worker node


<br><br>
 
 ----

## Installing a CNI

```bash
# Install the Tigera Operator (v3.30 for K8s 1.30)
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.30.5/manifests/tigera-operator.yaml

# Download the custom resources manifest
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.30.5/manifests/custom-resources.yaml
```

```bash
sed -i 's|192.168.0.0/16|10.10.0.0/16|g' custom-resources.yaml
```

```bash
kubectl create -f custom-resources.yaml
```

```bash
# Install calicoctl matching Calico version
curl -L https://github.com/projectcalico/calico/releases/download/v3.30.5/calicoctl-linux-amd64 -o calicoctl
chmod +x calicoctl
sudo mv calicoctl /usr/local/bin/
```


```bash
# Monitor & Verify
watch kubectl get pods -n calico-system
kubectl get pods -n tigera-operator

calicoctl version               # Verify version matches cluster
calicoctl node status           # Check node status
calicoctl get ippool -o wide    # List IP pools

# Test pod-to-pod networking
kubectl run test1 --image=busybox --rm -it --restart=Never -- \
  wget -qO- http://kubernetes.default.svc.cluster.local
# Check CNI config was written correctly
cat /etc/cni/net.d/10-calico.conflist
```

<br><br>

## Production Controllers & APIs


- Cert-Manager: Automates the issuance and renewal of TLS certificates from Let's Encrypt or private HashiCorp Vault instances using HTTP-01 or DNS-01 challenges.

- Prometheus Operator (kube-prometheus-stack): Deploys Prometheus, Grafana, and Alertmanager with pre-configured rules to monitor cluster metrics, control-plane health, and node resources.

<br>


### Metrics Server

```bash
kubectl apply -f \
https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

```bash
kubectl get pods -n kube-system | grep metrics
```

```bash
kubectl top nodes
kubectl get pods
```

<br>

### Bare-Metal Load Balancer (MetalLB)
check version [github](https://github.com/metallb/metallb/releases)

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.15.3/config/manifests/metallb-native.yaml
```

Create a ConfigMap with IP Range

```YAML
apiVersion: v1
kind: ConfigMap
metadata:
  name: metallb-config
  namespace: metallb-system
data:
  config: |
    address-pools:
    - name: default
      protocol: layer2
      addresses:
      - 10.244.0.0.240-10.244.0.0.250
```
apply the config:
```bash
kubectl apply -f metallb-config.yaml
```

```
kubectl get pods -n metallb-system
```

<br>


### NGINX Ingress Controller
check version [github](https://github.com/kubernetes/ingress-NGINX)

Bare-metal install command
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.2/deploy/static/provider/baremetal/deploy.yaml
```

Cloud install command
```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.2/deploy/static/provider/cloud/deploy.yaml
```

<br>

After installing MetalLB:
- Patch the ingress service to LoadBalancer:

```bash
kubectl patch svc ingress-nginx-controller -n ingress-nginx -p '{"spec": {"type": "LoadBalancer"}}'
```
MetalLB assigns an external IP behaves similar to cloud

<br>

## NFS


```bash
# only on k8s control plane
sudo apt install -y nfs-kernel-server nfs-common
# on all k8s nodes
sudo apt install -y nfs-common
```

```bash
sudo mkdir -p /srv/storage
sudo chown nobody:nogroup /srv/storage
sudo chmod 777 /srv/storage
```

```bash
nano /etc/exports


/srv/storage 192.168.8.0/24(rw,sync,no_subtree_check,no_root_squash)
# allows non-root ports to connect
/srv/storage 192.168.8.0/24(rw,sync,no_subtree_check,no_root_squash,insecure)
/srv/odoo/filestore    192.168.8.0/24(rw,sync,no_subtree_check,all_squash,anonuid=1001,anongid=1001)
/srv/postgres/backups  192.168.8.0/24(rw,sync,no_subtree_check,all_squash,anonuid=999,anongid=999)
/srv/shared/media      192.168.8.0/24(rw,sync,no_subtree_check,root_squash)
```

```bash
sudo exportfs -rav
# -ra re-export all, apply changes
# -v show what's actually exported + options

sudo systemctl restart nfs-kernel-server
sudo systemctl enable nfs-kernel-server
```

```bash
showmount -e nfs-server-ip # client view of exports
```


### NFS CSI Driver

```bash
#Verify installation
kubectl get pods -n kube-system | grep nfs
# get nfs-csi
kubectl get storageclass nfs-csi -o yaml

# replace or delete && apply
kubectl replace --force -f new-nfs-csi.yaml
kubectl delete storageclass nfs-csi && kubectl apply -f new-nfs-csi.yaml
```

install
```bash
curl -skSL https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/v4.11.0/deploy/install-driver.sh | bash -s v4.11.0 --

```

### Dynamic provisioner nfs-csi

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
provisioner: nfs.csi.k8s.io
parameters:
  server: 192.168.8.100
  share: /srv/odoo/filestore
reclaimPolicy: Delete
volumeBindingMode: Immediate
mountOptions:
  - nfsvers=4.1
```


Verify
```bash
kubectl get storageclass
```


(Optional) Set as Default StorageClass

```bash
kubectl patch storageclass nfs-csi -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```


odoo example


docker-compose.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: odoo-filestore-pvc
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: nfs-csi
  resources:
    requests:
      storage: 50Gi
---      
services:
  odoo:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: odoo_app
    restart: unless-stopped
    ports:
      - "8069:8069"   # main web UI
      - "8071:8071"   # xmlrpc
      - "8072:8072"   # longpolling (live chat / bus)

    volumeMounts:
     - name: filestore
       mountPath: /var/lib/odoo

    volumes:
      - name: filestore
        persistentVolumeClaim:
         claimName: odoo-filestore-pvc  
```

<br>
<br>

### Static Provisioning

```bash
sudo mkdir -p /srv/odoo/filestore/odoo-19-data
sudo chown -R 1001:1001 /srv/odoo/filestore/odoo-19-data
```

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: odoo-filestore-static-pv
spec:
  capacity:
    storage: 40Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: "" # Leave blank to prevent auto-provisioning triggers
  csi:
    driver: nfs.csi.k8s.io
    volumeHandle: odoo-filestore-static-unique-id
    volumeAttributes:
      server: 192.168.8.100 # Your kube1 IP
      share: /srv/odoo/filestore/odoo-19-data # Your custom path
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: odoo-filestore-pvc
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: "" # Must match the blank string in the PV
  resources:
    requests:
      storage: 40Gi
  volumeName: odoo-filestore-static-pv # Forces binding to your specific PV above
```

<br>


PresistentVolume

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: odoo-filestore-pv
spec:
  capacity:
    storage: 50Gi
  accessModes:
    - ReadWriteMany        # important for multiple Odoo pods
  nfs:
    server: 192.168.8.10
    path: /srv/odoo/filestore
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: odoo-filestore-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 50Gi
securityContext:
  runAsUser: 1001
  runAsGroup: 1001
  fsGroup: 1001      
```




<br>

## Calico: bad or conflicting IP pool

Create a new IP pool

```bash
cat <<EOF | kubectl apply -f -
apiVersion: crd.projectcalico.org/v1
kind: IPPool
metadata:
  name: correct-ipv4-ippool
spec:
  cidr: 10.244.0.0/16
  ipipMode: Always
  natOutgoing: true
  disabled: false
EOF
```
Disable the bad pool (don't delete yet)

```bash
calicoctl patch ippool new-ipv4-ippool -p '{"spec":{"disabled":true}}'
```
Restart
```bash
kubectl rollout restart deployment odoo-deployment
```
verify

```bash
kubectl get pods -o wide
```

delete the bad pool:
```bash
calicoctl delete ippool new-ipv4-ippool
```



