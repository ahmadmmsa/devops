#  DevOps Notes

> The brain dump of a hands-on homelabber who refuses to learn anything twice.

This repo is my personal **command-first cheat-sheet vault** — the stuff I actually run, not the
theory I skim. If a topic lives here, it means I reduced it to copy-pasteable commands with the
flags decoded inline, the gotchas flagged with `>`, and (where it matters) a full numbered runbook
so a 2 a.m. me can rebuild it half-asleep. KVM VMs, k8s clusters, HA PostgreSQL, NFS failover,
Docker, Terraform, Ansible — if I've broken it in the homelab, it's documented here.

**House style:** lead with the runnable command → explain flags as trailing `# comments` →
use `<placeholders>` so everything is a reusable template → call out the trap *and* the workaround.
Reference goes in flat cheat-sheets (TOC on top); multi-step procedures get strict Step 1→N runbooks
with an architecture diagram and port table first. A topic isn't "done" until it's a self-running
systemd service or a runbook I can hand to someone else.

---

##  Repo Map

Each folder has its own `README.md` index. Open the folder on GitHub and it shows up first.

```
devops/
├── README.md                 # you are here
│
├── Linux/                    # base OS toolbox
│   ├── Packages-System.md    # apt, system info, shell script template
│   ├── Networking.md         # interfaces, routes, DNS, SSH, firewall
│   ├── Processes-Services.md # processes, systemctl, logs, cron
│   ├── Files-Search.md       # find & grep, file listing, archives, disk & memory
│   ├── Users-Groups.md       # users, sudo, groups
│   ├── RHEL.md               # hardening & compliance: SELinux, OpenSCAP, FIPS
│   ├── Caddy.md              # Caddy install + Caddyfile reverse proxy
│   └── MyStuff.md            # personal desktop setup, aliases, download automation
│
├── Docker/
│   ├── Docker.md             # install, inspect, build/push, run, cleanup
│   ├── Compose.md            # docker-compose.yml examples
│   ├── Dockerfile.md         # Dockerfile patterns, BuildKit cache/secret mounts
│   └── Swarm.md              # multi-host orchestration: services, Raft quorum, stacks
│
├── Kubernetes/
│   ├── Kubectl.md            # day-to-day kubectl
│   ├── Install.md            # kubeadm install, init, join, Calico CNI
│   ├── Controllers.md        # Metrics Server, MetalLB, NGINX ingress
│   ├── NFS-Storage.md        # NFS CSI driver, dynamic + static provisioning
│   └── CI-CD.md              # Docker Hub + private registry workflows
│
├── HA/                       # Step 1→N runbooks
│   ├── PostgreSQL.md         # active/standby HA Postgres 18 (Patroni, etcd, HAProxy, Keepalived)
│   └── NFS.md                # DRBD + Pacemaker/Corosync active/passive NFS cluster
│
├── Virtualization/
│   ├── KVM.md                # install, virsh, cloud images, qemu-img, virt-customize
│   ├── KVM-Networking.md     # virbr0, NetworkManager bridge, libvirt networks
│   ├── KVM-Cloud-init.md     # cloud-init configs + seed ISO
│   ├── KVM-Automation.md     # end-to-end VM creation script
│   ├── Proxmox.md            # Proxmox VE 9.2: qm VMs, pct LXC, ZFS, Ceph, clustering
│   └── Hyper-V.md            # Hyper-V VM lifecycle + PowerShell provisioning scripts
│
├── Storage/                  # README compares the object stores
│   ├── NFS.md                # NFS server for POSIX mounts
│   ├── MinIO.md · Garage.md · SeaweedFS.md   # self-hosted S3
│
├── Databases/
│   ├── PostgreSQL.md         # client/server install + day-to-day psql
│   ├── pgloader.md           # migrating MSSQL / MySQL / SQLite → PostgreSQL
│   ├── SELECT.md             # reading data: WHERE, JOINs, GROUP BY, CTEs, window fns
│   ├── CREATE.md             # DDL: tables, types, constraints, indexes, views, ALTER
│   └── UPDATE.md             # writing data: INSERT, UPDATE, DELETE, UPSERT, transactions
│
├── IaC/
│   ├── Terraform.md          # install, core workflow, project layout, state
│   └── Ansible.md            # agentless config mgmt: inventory, ad-hoc, playbooks
│
├── Cloud/
│   ├── GCP.md                # gcloud: compute, GKE, VPC, HA VPN / Cloud Router / BGP
│   └── GCP-Terraform.md      # GCP resources with Terraform
│
└── Tools/
    ├── git.md                # Git + gh CLI: workflow, conventional commits, recovery
    └── vscode.md             # editor tweaks (multi-command, settings.json)
```

---

##  Quick jump

| ? | > |
|---|---|
| VM'ing | [KVM](Virtualization/KVM.md) · [Proxmox](Virtualization/Proxmox.md) · [Hyper-V](Virtualization/Hyper-V.md) |
| Clustering | [Kubernetes](Kubernetes/README.md) · [Docker Swarm](Docker/Swarm.md) |
| Get High | [HA PostgreSQL](HA/PostgreSQL.md) · [HA NFS](HA/NFS.md) |
|  SQL syntax | [SELECT](Databases/SELECT.md) · [CREATE](Databases/CREATE.md) · [UPDATE](Databases/UPDATE.md) |
| Migrate to Postgres | [pgloader](Databases/pgloader.md) |
| Codify infra | [Terraform](IaC/Terraform.md) · [Ansible](IaC/Ansible.md) |
| Harden a box | [RHEL](Linux/RHEL.md) · [Linux › Firewall](Linux/Networking.md#firewall) |
| Store stuff | [NFS](Storage/NFS.md) · [Object storage](Storage/README.md) |

---

*These are working notes — opinionated, homelab-tested, and occasionally ahead of (or behind) the
official docs. Trust the command, verify the gotcha.*
