# Kubernetes: Install

kubeadm install, control plane init, worker join, Calico CNI, and fixing a bad IP pool.

← [Kubernetes](README.md)

- [Installation](#installation)
- [Initialize control plane](#initialize-control-plane)
- [Control plane join command](#control-plane-join-command)
- [Installing a CNI](#installing-a-cni)
- [Calico: bad or conflicting IP pool](#calico-bad-or-conflicting-ip-pool)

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
