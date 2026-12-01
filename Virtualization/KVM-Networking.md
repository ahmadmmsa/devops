# KVM: Networking

libvirt default NAT bridge, a NetworkManager bridge, and custom libvirt networks.

← [Virtualization](README.md)

- [Use the libvirt default bridge (virbr0)](#use-the-libvirt-default-bridge-virbr0)
- [Create a bridge with NetworkManager (desktop, optional)](#create-a-bridge-with-networkmanager-desktop-optional)
- [Create a network definition for libvirt (optional)](#create-a-network-definition-for-libvirt-optional)


## Use the libvirt default bridge (virbr0)

```bash
sudo virsh net-start default
sudo virsh net-autostart default
```
> and in virt-install use the flag --network network=default 

## Create a bridge with NetworkManager (desktop, optional)
```bash
#Check interface Look for: enp3s0, eth0, ens33
ip link
#Create bridge br0
sudo nmcli connection add type bridge ifname br0 con-name br0
#Assign IP method (DHCP recommended for homelab)
sudo nmcli connection modify br0 ipv4.method auto
sudo nmcli connection modify br0 ipv6.method auto
#Attach your physical NIC to the bridge
#disable auto IP on NIC
sudo nmcli connection modify enp4s0 ipv4.method disabled
sudo nmcli connection modify enp4s0 ipv6.method ignore
#enslave it to bridge
sudo nmcli connection add type bridge-slave ifname enp4s0 master br0
#Bring everything up & Verify:
sudo nmcli connection up br0
sudo nmcli connection up bridge-slave-enp4s0
ip a show br0
```
```bash
#edit default network
sudo virsh net-edit default
```
create VM NIC:
```xml
<interface type='bridge'>
  <source bridge='br0'/>
  <model type='virtio'/>
</interface>
```
```bash
#check connection
nmcli connection show
```

## Create a network definition for libvirt (optional)

```bash
cat <<EOF > /tmp/bridge.xml
<network>
  <name>br0</name>
  <forward mode="bridge"/>
  <bridge name="br0"/>
</network>
EOF
```
custom isolated network:

```xml
<network>
  <name>custom-isolated-net</name>
  <bridge name='virbr10'/>
  <ip address='10.10.10.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.10.10.100' end='10.10.10.200'/>
    </dhcp>
  </ip>
</network>
```
internet access <forward mode='nat'/>
```xml
<network>
  <name>custom-public-net</name>
  <forward mode='nat'/> <bridge name='virbr10'/>
  <ip address='10.10.10.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.10.10.100' end='10.10.10.200'/>
    </dhcp>
  </ip>
</network>
```
```bash
# Define the network from the XML file
sudo virsh net-define /tmp/bridge.xml
# Start the network
sudo virsh net-start br0
# Configure the network to start automatically when the host boots
sudo virsh net-autostart br0
# virefy
sudo virsh net-list --all

```





<br>
