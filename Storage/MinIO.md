# MinIO

S3-compatible object storage with a full admin UI.

← [Storage](README.md)


Prerequisites:
```bash
sudo apt install -y docker.io docker-compose-v2 docker-buildx
```

```bash
# Create directory structure for MinIO configuration and persistent data
mkdir -p ~/minio-server/data

# Generate the Docker Compose file
cat <<EOF > ~/minio-server/docker-compose.yml
services:
  minio:
    image: quay.io/minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      - MINIO_ROOT_USER=admin
      - MINIO_ROOT_PASSWORD=StrongPassword123!
    volumes:
      - ./data:/data
    ports:
      - "9000:9000" # API Port
      - "9001:9001" # Web Console Port
    restart: unless-stopped
EOF

# Navigate to the directory and start the container in detached mode
cd ~/minio-server
docker compose up -d
```
web console at http://<your-server-ip>:9001 to create buckets and manage access keys



<br><br>
