# Dockerfile & BuildKit

Dockerfile patterns plus BuildKit cache and secret mounts.

← [Docker](README.md)

- [Advanced](#advanced)
- [Dockerfile](#dockerfile)

## Advanced



### BuildKit cache mounts — cache deps across builds

```dockerfile
# syntax=docker/dockerfile:1.7
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
```
```bash
DOCKER_BUILDKIT=1 docker build .
```

### Secret mounts — no secrets baked into layers

```dockerfile
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```
```bash
docker build --secret id=npmrc,src=$HOME/.npmrc .
```

## Dockerfile
```dockerfile
# Distroless / scratch — minimal attack surface
FROM scratch
COPY --from=build /app /app


# Multi-stage builds — slim images, separate build/runtime
FROM golang:1.22 AS build
WORKDIR /src
COPY . .
RUN go build -o app
FROM gcr.io/distroless/base
COPY --from=build /src/app /app
ENTRYPOINT ["/app"]
```



```bash
# Multi-arch builds — amd64 + arm64 in one push
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64 -t user/app:1.0 --push .

# SBOM + provenance — supply-chain attestation
docker buildx build --sbom=true --provenance=true -t user/app .
docker scout cves user/app          # vuln scan

# Resource limits
docker run --memory=512m --cpus=1.5 --pids-limit=100 app

# Read-only + drop caps — hardening
docker run --read-only --cap-drop=ALL --security-opt=no-new-privileges --tmpfs /tmp app

# pulls files from a dead/exited container. 
docker cp app:/app/out.json ./

# Squash build cache from registry
docker buildx build --cache-from=type=registry,ref=user/app:cache \
  --cache-to=type=registry,ref=user/app:cache,mode=max -t user/app .



```

Live restore / log rotation (/etc/docker/daemon.json)
 — keep containers running during daemon restart; stop logs eating disk. Use on every production host.

```json
{ 
"live-restore": true, 
"log-driver": "json-file", 
"log-opts": {"max-size":"10m","max-file":"3"} 
}
```
