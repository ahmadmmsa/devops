# KVM / libvirt

QEMU/KVM VMs from the CLI: install, virsh lifecycle, cloud images, qemu-img, virt-customize, resizing, transfer and port forwarding.

← [Virtualization](README.md)

- [Install](#install)
- [virsh commands](#virsh-commands)
- [Cloud images](#cloud-images)
- [qemu-img commands](#qemu-img-commands)
- [virt-customize commands](#virt-customize-commands)
- [Increase RAM and CPU](#increase-ram-and-cpu)
- [Image transfer & port forwarding](#image-transfer--port-forwarding)

## Install

stable libvirt stack:
```bash
sudo apt install ovmf qemu-system-x86 qemu-utils libvirt-daemon-system libvirt-clients bridge-utils virt-manager cloud-image-utils libguestfs-tools osinfo-db libosinfo-bin -y
```

add user to libvirt:
```bash
sudo usermod -aG libvirt $USER
newgrp libvirt
```
<br>

## virsh commands

```bash
virsh list                  # active/running
virsh list --all            # all VMs
virsh net-list --all        # list network profiles

virsh start <vm_name>
virsh shutdown <vm_name>
virsh reboot <vm-name>
virsh destroy <vm_name>
virsh suspend <vm_name>
virsh resume <vm_name>

virsh autostart <vm_name>               #start automatically
virsh autostart --disable <vm_name>     # to disable

# start all vms
for vm in $(virsh list --inactive --name); do virsh start "$vm"; done
# shutdown all running vms
for vm in $(virsh list --state-running --name); do virsh shutdown "$vm"; done
# reboot all vms
for vm in $(virsh list --state-running --name); do virsh reboot "$vm"; done


# Delete
# list all the block devices (vhds,CD-ROM,ISOs) attached
# dom "domain", blklist "block device list"
virsh domblklist <vm_name>
# Deletes registration/config XML profile
virsh undefine <vm_name>
# remove all boot drives and disks for that vm
virsh undefine <vm_name> --remove-all-storage
virsh undefine <vm-name> --remove-all-storage --snapshots-metadata
# Delete the physical file
rm /var/lib/libvirt/images/vm_name.qcow2

```

## Cloud images
```bash
aria2c -x 16 -s 16 https://*.img
```
- https://cloud-images.ubuntu.com/releases/24.04/release/ubuntu-24.04-server-cloudimg-amd64.img
- https://cloud-images.ubuntu.com/releases/26.04/release/ubuntu-26.04-server-cloudimg-amd64.img
- https://cloud.debian.org/images/cloud/bookworm/latest/debian-12-generic-amd64.qcow2
- https://dl.rockylinux.org/pub/rocky/9/images/x86_64/Rocky-9-GenericCloud.latest.x86_64.qcow2
- https://repo.almalinux.org/almalinux/9/cloud/x86_64/images/AlmaLinux-9-GenericCloud-latest.x86_64.qcow2
- https://download.fedoraproject.org/pub/fedora/linux/releases/44/Cloud/x86_64/images/Fedora-Cloud-Base-Generic-44-1.7.x86_64.qcow2

## qemu-img commands


```bash
# Create qcow2
qemu-img create -f qcow2 -F qcow2 -b \ 
 ubuntu-26.04-server-cloudimg-amd64.img ubuntu-26.04-server.qcow2

# Change img size
qemu-img resize /var/lib/libvirt/images/vms/disk.qcow2 +20G
#in vm run to expand partition
sudo growpart /dev/vda 1
sudo resize2fs /dev/vda1
df -h /

qemu-img check /var/lib/libvirt/images/vms/disk.qcow2

qemu-img convert -f raw -O qcow2 ubuntu-base.img ubuntu-base.qcow2
```

<br>

## virt-customize commands

```bash
virt-customize -a /var/lib/libvirt/images/vms/disk.qcow2 \
  --run-command 'useradd -m -s /bin/bash admin' \
  --run-command 'echo "admin:SecretPassword123" | chpasswd' \
  --run-command 'usermod -aG sudo admin'

virt-customize -a /var/lib/libvirt/images/vms/disk.qcow2 \
  --upload /path/to/local/01-netcfg.yaml:/etc/netplan/01-netcfg.yaml

virt-customize -a /var/lib/libvirt/images/vms/disk.qcow2 \
  --install curl,git,htop    
```

<br>

## Increase RAM and CPU

```bash
sudo virsh setmaxmem kube2 4194304 --config
sudo virsh setmem kube2 4194304 --config
```

```bash
sudo virsh setvcpus kube2 4 --config --maximum
sudo virsh setvcpus kube2 4 --config
```


<br>

## Image transfer & port forwarding

```bash
# transferring images to another server
scp -r root@192.168.8.70:/var/lib/libvirt/images/vms/ .
# or if rsync installed on both server and client
rsync -avz --sparse -e ssh root@192.168.8.70:/var/lib/libvirt/images/vms/ ./vms/

# allow kvm server 192.168.8.70 to route traffic using the default bridged nat
sudo iptables -I FORWARD -o virbr0 -d 192.168.122.0/24 -j ACCEPT

# add route to client to connect to kvm's VMs
sudo ip route add 192.168.122.0/24 via 192.168.8.70

#port forwarding examples 192.168.8.70 kvm server
# For SSH (Forwarding Host Port 2222 -> VM Port 22)
# To connect: ssh user@192.168.8.70 -p 2222
sudo iptables -t nat -A PREROUTING -p tcp --dport 2222 -j DNAT --to-destination 192.168.122.50:22
sudo iptables -A FORWARD -p tcp -d 192.168.122.50 --dport 22 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT

# For PostgreSQL (Forwarding Host Port 5432 -> VM Port 5432)
# To connect: 192.168.8.70:5432
sudo iptables -t nat -A PREROUTING -p tcp --dport 5432 -j DNAT --to-destination 192.168.122.50:5432
sudo iptables -A FORWARD -p tcp -d 192.168.122.50 --dport 5432 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
```
