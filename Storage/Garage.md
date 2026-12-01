# Garage v2.x

Lightweight, masterless S3-compatible object storage.

← [Storage](README.md)

- [Configuration](#configuration)
- [Systemd Service](#systemd-service)
- [Firewall](#firewall)
- [Testing](#testing)


```bash
sudo useradd --system --home /var/lib/garage --shell /usr/sbin/nologin garage
sudo mkdir -p /etc/garage /var/lib/garage/meta /var/lib/garage/data
sudo chown -R garage:garage /var/lib/garage
```
Download Garage

```bash
VERSION="2.3.0"

curl -LO \
https://garagehq.deuxfleurs.fr/_releases/${VERSION}/x86_64-unknown-linux-musl/garage

chmod +x garage
sudo mv garage /usr/local/bin/

garage --version
```


```bash
# Generate RPC Secret & Save the generated value
openssl rand -hex 32

# expected:
# 4b0b8ab8b02f4f7f4b6b6c1d5d38d9d68f90e3c1e2d6cbf7d15db43c7dcb8fa8
```

## Configuration

```bash
sudo nano /etc/garage/garage.toml
```

```toml
metadata_dir = "/var/lib/garage/meta"
data_dir = "/var/lib/garage/data"

db_engine = "sqlite"

replication_factor = 1

rpc_bind_addr = "127.0.0.1:3901"
rpc_public_addr = "127.0.0.1:3901"

rpc_secret = "REPLACE_WITH_SECRET"

[s3_api]
api_bind_addr = "0.0.0.0:3900"
s3_region = "us-east-1"

[s3_web]
bind_addr = "127.0.0.1:3902"
root_domain = ".web.local"
```

```bash
sudo chown root:garage /etc/garage/garage.toml
sudo chmod 640 /etc/garage/garage.toml
```

## Systemd Service

```bash
sudo nano /etc/systemd/system/garage.service
```

```ini
[Unit]
Description=Garage Object Storage
After=network-online.target
Wants=network-online.target

[Service]
Type=simple

User=garage
Group=garage

ExecStart=/usr/local/bin/garage server -c /etc/garage/garage.toml

Restart=always
RestartSec=5

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true

ReadWritePaths=/var/lib/garage

MemoryDenyWriteExecute=true
LockPersonality=true
RestrictRealtime=true
RestrictNamespaces=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now garage

systemctl status garage

journalctl -u garage -f
```

## Firewall

```bash
sudo ufw allow 3900/tcp

# Verify:
ss -tulpn | grep garage
```
## Testing

```bash
curl http://localhost:3900

# Expected:
# <ListAllMyBucketsResult>
```

<br><br>
