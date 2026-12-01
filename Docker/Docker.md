# Docker CLI

Single-host containers: install, inspect/debug, build and push, run/stop, cleanup, save/load.

← [Docker](README.md)

- [Packages](#packages)
- [Inspect / debug](#inspect--debug)
- [List](#list)
- [Build](#build)
- [Run & Stop](#run--stop)
- [Remove](#remove)
- [Save & Load](#save--load)
- [Swarm](#swarm)

## Packages
```bash
sudo apt install -y docker.io docker-compose-v2 docker-buildx
```
```bash
sudo usermod -aG docker $USER
```
```bash
newgrp docker
```

## Inspect / debug
```bash
docker compose logs -f
docker compose logs -f odoo  # follow logs
docker exec -it app sh
docker inspect --format '{{.State.Pid}}' app
nsenter -t <pid> -n ip addr      # enter container netns from host
#Inspect image layers / size
docker history --no-trunc app
dive user/app                    # interactive layer explorer
```

## List
```bash
docker images
docker images | grep my-app

docker compose ps   # see what's running
docker ps           # running containers with ports
docker ps -aq       # all container IDs (running & stopped)

docker volume ls    # List Volumes
docker ps -a --format '{{ .Names }} - {{ .Mounts }}' # volumes mounted to container

sudo ss -tulpn | grep docker   # Show Docker-related listening ports
# show with filters
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"

docker ps -q | xargs -I {} docker inspect -f \
'{{.Name}} | {{.Config.Image}} | IP={{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}} | Ports={{range $p, $conf := .NetworkSettings.Ports}}{{$p}} -> {{(index $conf 0).HostIp}}:{{(index $conf 0).HostPort}} {{end}}' {}

docker inspect -f '{{.Name}} -> {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $(docker ps -q)
```

## Build

```bash
docker compose up -d --build   # build and run

docker build -t my-api:latest -t my-api:1.0.0 --no-cache .
docker build --network host -t my-app/backend:latest .
docker build -t my-app:1.0 .

# tag & push to registry
docker tag my-api:latest 192.168.8.25:5000/my-api:latest
docker push 192.168.8.25:5000/my-api:latest
```

## Run & Stop

```bash
# stop & remove
docker stop $(docker ps -q) && docker rm $(docker ps -aq)

docker compose up -d           # subsequent runs (detached)
docker compose down            # stop and remove containers
docker compose down -v         # same + deletes volumes (careful: wipes filestore)

docker compose stop          # stop containers but don't remove them
docker compose start         # start them back up after stop
docker compose restart       # restart containers

docker run --env-file .env -p 8000:8000 --name my-api my-api:latest
docker run -d --env-file .env -p 8000:8000 --name my-api my-api:latest  # run -d detached

# Network
docker network create --internal backend # isolated unreachable from internet
docker run --network backend db
```

## Remove

```bash
docker rm -f container-id     # remove container
docker rmi -f image-id        # remove image
docker volume rm volume-id    # remove volume

docker rm -f $(docker ps -aq)             # all containers
docker rmi -f $(docker images -q)         # all images
docker volume rm $(docker volume ls -q)   # all volumes

docker image prune                # remove all unused images
docker system prune -a --volumes  # remove anonymous volumes
docker system prune -a            # removes all stopped containers
docker volume prune -f            # remove all unused volumes

# prune aggressively
docker system prune -af --volumes
docker builder prune -af
```

## Save & Load
```bash
docker save -o my-api.tar my-api:latest   # Save image to a file
docker load -i my-api.tar                 # Load it back on another machine
```

## Swarm
Multi-host orchestration (init, join, nodes, autolock, leave) lives in [Swarm](Swarm.md).



<br>
