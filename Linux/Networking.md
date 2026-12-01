# Linux: Networking

Interfaces, routes, DNS, SSH and the firewall.

← [Linux](README.md)

- [Networking](#networking)
- [SSH](#ssh)
- [Firewall](#firewall)

## Networking
monitoring
```bash
sudo iftop    # apt install iftop
nload         # apt install nload .. Left & Right arrow to show active interfaces
sudo nethogs  # apt install nethogs

sar -n DEV 1

sudo lsof -i :80  # Find process using port

netstat -tulpn    # Network statistics
ss -tulpn         # Socket statistics
```

Disable cloud-init networking
```bash
echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

Netplan config
```bash
nano /etc/netplan/50-cloud-init.yaml
```

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.8.120/24
      routes:
        - to: default
          via: 192.168.8.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
```
```bash
netplan apply
reboot
```

Get private IP
```bash
hostname -I | awk '{print $1}'
```
```bash
ip -4 addr show scope global | grep inet | awk '{print $2}' | cut -d/ -f1
```
```bash
ip -4 -o addr show | awk '{print $4}' | cut -d/ -f1
```
```bash
ip route get 1.1.1.1 | awk '{print $7}'
```

Get Public IP
```bash
curl ifconfig.me
# OR
wget -qO- eth0.me
# using Python 3
python3 -c "import socket; from urllib.request import urlopen; old_getaddrinfo = socket.getaddrinfo; socket.getaddrinfo = lambda *args, **kwargs: old_getaddrinfo(args[0], args[1], socket.AF_INET, *args[3:]); print(urlopen('https://ifconfig.me').read().decode())"
```

iproute2
``` bash
# show all interfaces
ip a
# Show only active interfaces
ip -brief address
# Show routing table
ip route
# show neighbour
ip neigh
ip neigh flush all

# Port & Socket Inspection (ss)
ss -tulnp
# t → TCP
# u → UDP
# l → listening
# n → numeric (no DNS)
# p → process info

# Filter specific port
ss -tulnp | grep 5432
# Check DB server exposure
ss -tulnp | grep -E '5432|3306'

# Traffic Control (tc)
# Show queueing disciplines
tc qdisc show
# Limit bandwidth (example)
tc qdisc add dev eth0 root tbf rate 1mbit burst 32kbit latency 400ms

ping host
whois domain

# Get DNS information for domain
dig domain
# Reverse lookup host
dig -x host

# Download file & Continue download
wget file
wget -c file
```
aria2 fast download

```bash
aria2c -x 16 -s 16 https://link       # sudo apt install aria2
aria2c -i uris.txt                    # download multiple links from file
```

Disable IPv6
``` bash
nano /etc/sysctl.conf
```
```
sysctl -p
```
---

## SSH

scp & rsync
```bash
rsync -a --rsync-path="sudo rsync" extra-addons/ \
  user@hostname:/srv/odoo/default/odoo-addons-pvc/pvc-d60c8985-5af3-43b8-bd28-e2ba2801e594/
  
scp user@hostname:/path/file.txt /tmp/
scp user@hostname:/path/file.txt ~/

scp -r user@hostname:/var/lib/libvirt/images/vms/ .
ssh -t user@hostname "sudo tar -cf - /path/to/secure-file.txt" | tar -xf -
```

```bash
ssh -p 2222 user@hostname               # SSH with specific port
ssh -i ~/.ssh/key.pem user@hostname     # SSH with key authentication
ssh -L 8080:localhost:80 user@hostname  # SSH tunnel

ssh-keygen -t ed25519 -C "user"
# Generates: 
# id_ed25519      private key
# id_ed25519.pub  public key

# Creating .ppk to use with PuTTY or WinSCP
# Use PuTTYgen:
# Open PuTTYgen > Load > Change file filter to: All Files (*.*)
# Select your id_ed25519 (private key) > Save private key
```

```bash
nano ~/.ssh/authorized_keys
```

add public key to server

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub john@192.168.8.120
```

will create & add key on '192.168.8.120' /home/john/.ssh/authorized_keys
or

```bash
cat ~/.ssh/id_ed25519.pub | ssh john@192.168.8.120 "sudo sh -c 'cat >> /root/.ssh/authorized_keys'" 
```

```bash
# user john has to be a user on '192.168.8.120' with root access
# john has passwordless sudo (NOPASSWD in /etc/sudoers)
```

Verify SSH configuration

```bash
nano /etc/ssh/sshd_config
```

```bash
# find
# prohibit-password = key-based root login allowed, 
# password login blocked (recommended)
PermitRootLogin prohibit-password
PubkeyAuthentication yes

sudo systemctl reload sshd
```
---

## Firewall

``` bash
ufw status verbose
# List rules & delete
ufw status numbered
ufw delete 3
# allow ports
ufw allow 22/tcp
ufw allow 5432/tcp
# Blocking a Specific IP Address
ufw deny from 203.0.113.50
# Disables UFW and resets to default factory rules
sudo ufw reset

iptables -L
# list riles & delete
iptables -L INPUT --line-numbers -n
iptables -D INPUT 3
# allow ports
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 5432 -j ACCEPT
# blocking an ip
iptables -A INPUT -s 203.0.113.50 -j DROP

journalctl -xe | grep ufw
```
---
