# Kubernetes CI/CD

Getting images from a build host into the cluster: what CI/CD means, which platforms do it, and the two homelab workflows I use (Docker Hub, and a private registry). Cluster setup lives in [Kubernetes](README.md).

- [CI vs CD](#ci-vs-cd)
- [Platforms](#platforms)
- [Image update automation](#image-update-automation)
- [Docker Hub workflow](#docker-hub-workflow)
- [Private registry workflow](#private-registry-workflow)
  - [Step 1: Run the registry](#step-1-run-the-registry)
  - [Step 2: Trust the registry on every k8s node](#step-2-trust-the-registry-on-every-k8s-node)
  - [Step 3: Build, tag & push](#step-3-build-tag--push)
  - [Step 4: Deploy](#step-4-deploy)

## CI vs CD
```
               [ CI: Automated Build & Test ]
                             │
                             ▼
               [ CD: The Final 'D' Phase ]
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
    [ Continuous Delivery ]       [ Continuous Deployment ]
    Stops before production       Goes straight to production
    Requires a manual click       Fully automated release
```

## Platforms
**Hosted SaaS, integrated with Git**
- GitHub Actions: free tiers, simple setup, massive ecosystem, GitHub dominates source hosting
- GitLab CI/CD
- Bitbucket Pipelines
- Azure DevOps Pipelines
- AWS CodePipeline
- Google Cloud Build

**Dedicated platforms (popular before GitHub Actions)**
- CircleCI · Travis CI · Semaphore CI · Buildkite · TeamCity · Bamboo

**Deployment platforms (PaaS, CI and CD together)**
- Vercel · Netlify · Render · Fly.io · Railway · Heroku

**Self-hosted**
- Jenkins · Jenkins X (now JayeX) · Woodpecker CI · Drone CI · Concourse CI · GoCD

## Image update automation
These watch registries and update manifests when a new image appears.
- Argo CD Image Updater
- Flux Image Automation Controller
- Keel
- Renovate
- Dependabot

## Docker Hub workflow
From the control plane, build and push:
```bash
docker login
docker build -t <dockerhub-user>/backend:latest .
docker push <dockerhub-user>/backend:latest
```
Then reference the image in a Deployment and expose it:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-name
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app-name
  template:
    metadata:
      labels:
        app: my-app-name
    spec:
      containers:
      - name: my-app-name
        image: <dockerhub-user>/<dockerhub-image>:latest
        ports:
        - containerPort: 3001
---
apiVersion: v1
kind: Service
metadata:
  name: my-app-name
spec:
  type: NodePort
  selector:
    app: my-app-name
  ports:
  - port: 3001
    targetPort: 3001
```

## Private registry workflow
Kubernetes pulls the image from a registry on the LAN instead of Docker Hub.

| Host | Role |
|---|---|
| 192.168.8.25 | Build server + private Docker registry (`:5000`) |
| 192.168.8.100 | Kubernetes control plane |
| 192.168.8.101 | Kubernetes worker |

Flow: build on .25 → push to `192.168.8.25:5000` → nodes trust that registry → Deployment references the image → Kubernetes pulls it.

### Step 1: Run the registry
On the build server:
```bash
sudo apt install -y docker.io docker-compose-v2 docker-buildx
ufw allow 5000/tcp
docker run -d --name registry -p 5000:5000 --restart unless-stopped registry:2
```

### Step 2: Trust the registry on every k8s node
Run on **all** nodes (control plane and workers). `<registry-ip>` is `192.168.8.25` here, or `192.168.8.100` if the registry runs on the control plane.
```bash
sudo mkdir -p /etc/containerd/certs.d/<registry-ip>:5000
sudo tee /etc/containerd/certs.d/<registry-ip>:5000/hosts.toml > /dev/null <<EOF
server = "http://<registry-ip>:5000"

[host."http://<registry-ip>:5000"]
  capabilities = ["pull", "resolve"]
  skip_verify = true
EOF
sudo systemctl restart containerd
sudo systemctl status containerd
```
> The registry is plain HTTP. Without this `hosts.toml`, containerd tries HTTPS and pods sit in `ImagePullBackOff`.

### Step 3: Build, tag & push
On the build host, in the project folder:
```bash
docker compose up -d --build
docker tag app-name:latest 192.168.8.25:5000/app-name:latest
docker push 192.168.8.25:5000/app-name:latest
```

### Step 4: Deploy
On the control plane, `deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-name
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app-name
  template:
    metadata:
      labels:
        app: app-name
    spec:
      containers:
        - name: backend
          image: 192.168.8.25:5000/app-name:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 3000
```
```bash
kubectl apply -f deployment.yaml
```
> `imagePullPolicy: Always` makes every rollout re-pull `:latest`. Without it, nodes keep the cached image and your push never shows up.
