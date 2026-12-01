# SeaweedFS 4.32

S3-compatible object storage built for millions of small files.

← [Storage](README.md)

- [Systemd Service](Garage.md#systemd-service)
- [Firewall](Garage.md#firewall)
- [Testing](Garage.md#testing)


```bash
sudo useradd --system --home /var/lib/seaweedfs --shell /usr/sbin/nologin seaweedfs
sudo mkdir -p /var/lib/seaweedfs/master /var/lib/seaweedfs/volume
sudo chown -R seaweedfs:seaweedfs /var/lib/seaweedfs
```

Download SeaweedFS

```bash
SEAWEED_VERSION="4.32"

curl -LO \
https://github.com/seaweedfs/seaweedfs/releases/download/${SEAWEED_VERSION}/linux_amd64.tar.gz
```

Extract:

```bash
tar -xzf linux_amd64.tar.gz weed
sudo mv weed /usr/local/bin/
rm linux_amd64.tar.gz

weed version
```

## Systemd Service

```bash
sudo nano /etc/systemd/system/seaweedfs.service
```

```ini
[Unit]
Description=SeaweedFS Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple

User=seaweedfs
Group=seaweedfs

ExecStart=/usr/local/bin/weed server \
  -dir=/var/lib/seaweedfs/volume \
  -mdir=/var/lib/seaweedfs/master \
  -s3 \
  -s3.port=8333 \
  -master.port=9333 \
  -volume.port=8080

Restart=always
RestartSec=5

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true

ReadWritePaths=/var/lib/seaweedfs

MemoryDenyWriteExecute=true
LockPersonality=true
RestrictRealtime=true
RestrictNamespaces=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now seaweedfs

systemctl status seaweedfs

journalctl -u seaweedfs -f
```

## Firewall

```bash
sudo ufw allow 8333/tcp

# Optional administration ports:
sudo ufw allow 9333/tcp
sudo ufw allow 8080/tcp

# Verify:
ss -tulpn | grep weed
```


## Testing

```bash
curl http://localhost:8333
```

```bash
curl http://localhost:9333/dir/status
```
