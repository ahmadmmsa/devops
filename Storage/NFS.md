# NFS Server

NFS server for POSIX-compliant file mounts.

← [Storage](README.md)

- [Configuring Permanent Mount /etc/fstab](#configuring-permanent-mount-etcfstab)

if you require POSIX-compliant file mounting

```bash
# Update package lists and install the NFS server daemon
sudo apt update
sudo apt install -y nfs-kernel-server

# Create the directory you want to share
sudo mkdir -p /mnt/nfs_share

# Remove restrictive permissions so client machines can read/write
sudo chown nobody:nogroup /mnt/nfs_share
sudo chmod 777 /mnt/nfs_share

# Append the export configuration (Replace 192.168.8.0/24 with actual client subnet)
echo "/mnt/nfs_share 192.168.8.0/24(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports

# Apply export configuration
sudo exportfs -a

# Restart and enable the service to persist across reboots
sudo systemctl restart nfs-kernel-server
sudo systemctl enable nfs-kernel-server
```

## Configuring Permanent Mount /etc/fstab

```bash
echo "192.168.8.70:/mnt/storage /mnt/odoo_data nfs rw,hard,timeo=600,retrans=2,_netdev 0 0" | sudo tee -a /etc/fstab
sudo mount -a
```
```bash
# rw       Read/Write
# hard     if the connection drops, processes will wait for the server to come.
# _netdev  Tells OS to wait until the network is fully up and running.
# noresvport  use any available unreserved network port
# tcp alongside vers=4 is redundant
# nfsvers=n linux parameter, vers=n cross-platform compatibility macos,solaris,BSD.

# verify
df -h
```

```yml
# setup volume with server ip
services:
  web:
    image: odoo:19.0
    container_name: odoo_app
    ports:
      - "8069:8069"
    volumes:
      - odoo-filestore:/var/lib/odoo
      - ./odoo.conf:/etc/odoo/odoo.conf
      - ./extra-addons:/mnt/extra-addons
volumes:
  odoo-filestore:
    driver: local
    driver_opts:
      type: nfs
      o: addr=<NFS-SERVER-IP>,nfsvers=4,rw
      device: ":/srv/odoo/filestore"

# hard and timeout parameters. 
# prevents the container from locking if connection to NFS server drops.
# o: addr=192.168.8.70,nfsvers=4,rw,hard,timeo=600,retrans=2


# setup volume using the Permanent Mount in /etc/fstab
services:
  web:
    image: odoo:19.0
    container_name: odoo_app
    ports:
      - "8069:8069"
    volumes:
      - /mnt/odoo_data:/var/lib/odoo
      - ./odoo.conf:/etc/odoo/odoo.conf:ro
      - ./extra-addons:/mnt/extra-addons
```

<br><br>
