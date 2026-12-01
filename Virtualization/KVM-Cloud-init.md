# KVM: Cloud-init

cloud-init meta-data, user-data and network-config, and building the seed ISO.

← [Virtualization](README.md)

- [Cloud-init config files](#cloud-init-config-files)
- [Build cloud-init ISO](#build-cloud-init-iso)

## Cloud-init config files

### meta-data
```bash
cat <<EOF > meta-data
instance-id: $(uuidgen || echo i-abcdefg)
local-hostname: vm-$(uuidgen | tr -d '-' | cut -c1-8)
EOF
```

### user-data
```bash
cat <<EOF > user-data.yaml
#cloud-config
users:
  - name: ahmad
    shell: /bin/bash
    lock_passwd: false
    passwd: "hashed-password"
    sudo: "ALL=(ALL) NOPASSWD:ALL"
    groups: users, admin
    ssh_authorized_keys:
      - ssh-ed25519 ... ahmad@homelab
growpart:
  mode: auto
  devices: ['/']

resize_rootfs: true      
EOF
```

<br>

### runcmd examples

install and enable a service
```bash
package_update: true

runcmd:
  - apt-get install -y nginx
  - systemctl enable nginx
  - systemctl start nginx
```
deploy app from git
```bash
runcmd:
  - apt-get install -y git
  - git clone https://github.com/example/app.git /opt/app
  - cd /opt/app && ./install.sh
```
create user environment
```bash
runcmd:
  - useradd -m devuser
  - mkdir -p /home/devuser/.ssh
  - echo "ssh-rsa AAAA..." > /home/devuser/.ssh/authorized_keys
  - chown -R devuser:devuser /home/devuser/.ssh
```
kubernetes Prerequisites
```bash
write_files:
  - path: /etc/modules-load.d/k8s.conf
    content: |
      overlay
      br_netfilter

  - path: /etc/sysctl.d/99-kubernetes.conf
    content: |
      net.bridge.bridge-nf-call-iptables = 1
      net.bridge.bridge-nf-call-ip6tables = 1
      net.ipv4.ip_forward = 1

runcmd:
  - swapoff -a
  - sysctl --system
```

### bootcmd examples

sysctl / kernel tuning
```bash
bootcmd:
  - sysctl -w net.core.somaxconn=1024
  - sysctl -w vm.swappiness=10

# somaxconn: controls the Maximum Socket Connections
# To prevent "Connection Refused" errors during traffic spikes.

# swappiness: controls the Swap Tendency
# running a Database (PostgreSQL, MongoDB) or In-Memory Cache (Redis)
# To keep apps in RAM and avoid slow disk-access speeds.  
```

ensure module loaded
```bash
bootcmd:
  - modprobe br_netfilter
  - sysctl -w net.bridge.bridge-nf-call-iptables=1
```

fix datasource / networking quirk
```bash
bootcmd:
  - ip link set dev eth0 up
  - dhclient -v eth0
```

<br>

> to generate hashed yescrypt password & ssh key

```bash
mkpasswd -m yescrypt "password"
```
```bash
ssh-keygen -t ed25519 -C "user"
```

<br>

### network-config

assign macaddress & ip (recommended)
```bash
cat <<EOF > network-config
version: 2
renderer: networkd
ethernets:
  net0:
    match:
      macaddress: 52:54:00:c8:ed:73
    set-name: eth0
    dhcp4: no
    addresses:
      - 192.168.8.200/24
    routes:
      - to: default
        via: 192.168.8.1
    nameservers:
      addresses: [8.8.8.8, 1.1.1.1]
EOF
```

or interface specific
```bash
cat <<EOF > network-config
version: 2
renderer: networkd
ethernets:
  ens2:
    dhcp4: no
    addresses:
      - 192.168.8.202/24
    routes:
      - to: default
        via: 192.168.8.1
    nameservers:
      addresses: [8.8.8.8, 1.1.1.1]
EOF
```

<br>

## Build cloud-init ISO
```bash
cloud-localds -v seed.iso user-data.yaml meta-data -N network-config
```

<br>

Create VM using virt-install

mac assigned
```bash
virt-install \
  --name server-mac-config --memory 2048 --vcpus 2 \
  --disk path=./ubuntu-26.04-server-3.img,device=disk,bus=virtio --disk path=./seed.iso,device=cdrom \
  --network bridge=br0,mac=52:54:00:c8:ed:73 \
  --graphics none --osinfo generic --import
```

interface specific
```bash
virt-install \
  --name my-cloud-vm2 --memory 2048 --vcpus 2 \
  --disk path=./ubuntu-26.04-server.img,device=disk,bus=virtio --disk path=./seed.iso,device=cdrom \
  --network bridge=br0 \
  --graphics none --osinfo generic --import
```

<br>
