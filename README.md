# My Homelab

![Status: Work in Progress](https://img.shields.io/badge/status-work%20in%20progress-orange)
![Ansible](https://img.shields.io/badge/provisioning-ansible-EE0000?logo=ansible&logoColor=white)
![Docker Compose](https://img.shields.io/badge/deploy-docker%20compose-2496ED?logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/proxy-traefik-24A1C1?logo=traefikproxy&logoColor=white)
![Talos Linux](https://img.shields.io/badge/kubernetes-talos%20linux-FF7300?logo=talos&logoColor=white)
![Flux](https://img.shields.io/badge/gitops-flux-5468FF?logo=flux&logoColor=white)

Ansible playbooks, Docker Compose configurations and Kubernetes manifests for my self-hosted homelab: a segmented setup with an internal **LAN server** for private services, a **DMZ server** for anything exposed to the internet, and a **DMZ Kubernetes cluster** for stateless internet-facing services. Each Docker host is fronted by its own Traefik reverse proxy with automatic Let's Encrypt certificates. Ansible provisions the hosts themselves (Proxmox, the Docker VMs and a cloud VPS), Docker Compose runs the services on the Docker hosts, and the Kubernetes cluster runs Talos Linux and is deployed from this repo by Flux.

> 🚧 **Work in progress.** This repo is actively being built out. Services, layout and conventions may change without notice, and more of the lab (Terraform for Proxmox, GitOps for both Ansible and Compose, a LAN Kubernetes cluster) will be added over time. See the [Roadmap](#roadmap).

---

## Architecture

The lab is built on a Proxmox host. Everything except the access point runs as a VM on it: OPNsense (routing and firewall), TrueNAS (storage), the two Docker hosts, LAN-Server and DMZ-Server, and the three nodes of the DMZ Kubernetes cluster. An OpenWrt device serves purely as a wireless access point and managed switch. Outside the house, a small cloud VPS runs WireGuard.

| Component | Runs as | Role |
| --- | --- | --- |
| **Proxmox** | Bare metal | Hypervisor |
| **OPNsense** | Proxmox VM | Router, firewall, network segmentation |
| **TrueNAS** | Proxmox VM | Storage, NAS shares for Docker volumes and backups |
| **LAN-Server** | Proxmox VM | Docker host for internal services |
| **DMZ-Server** | Proxmox VM | Docker host for internet-facing services |
| **DMZ cluster** (`DMZ-K8s-01`–`DMZ-K8s-03`) | 3 Proxmox VMs (Talos Linux) | Kubernetes cluster for stateless internet-facing services |
| **OpenWrt** | Dedicated device | Wireless access point and managed switch |
| **Cloud-Server** | Cloud VPS (Debian) | WireGuard endpoint with IP forwarding |

### Network

OPNsense segments the network into four VLANs:

| VLAN | Name | Purpose |
| --- | --- | --- |
| 10 | **LAN** | Trusted devices and internal services |
| 20 | **UNTRUSTED** | Devices that shouldn't reach the rest of the network |
| 30 | **IOT** | Smart home and IoT devices |
| 40 | **DMZ** | Internet-facing services |

### Docker hosts

Docker workloads are split across two VMs, one in the LAN VLAN and one in the DMZ VLAN:

| Host | VLAN | Address | Role |
| --- | --- | --- | --- |
| **LAN-Server** | 10 | `10.1.1.253` | Internal-only services: home automation, media management, DNS, passwords, monitoring, dashboards |
| **DMZ-Server** | 40 | `10.1.4.2` | Internet-facing services: media streaming, file sharing, Git, video calls, notifications |

```mermaid
flowchart LR
    Internet((Internet)) --> FW[OPNsense]
    FW --> DMZ
    FW --> LAN

    subgraph DMZ["DMZ-Server · VLAN 40 · 10.1.4.2"]
        TD[Traefik DMZ<br/>HTTP-01 challenge] --> DS[Jellyfin · Gitea · Pingvin Share<br/>Jitsi Meet · Gotify]
    end

    subgraph K8S["DMZ cluster · VLAN 40 · Talos Linux"]
        TK[Traefik ingress<br/>10.1.4.20 via MetalLB] --> KS[LibreSpeed · OpenSpeedTest]
    end

    subgraph LAN["LAN-Server · VLAN 10 · 10.1.1.253"]
        TL[Traefik LAN<br/>Cloudflare DNS-01 wildcard] --> LS[Home Assistant · Immich · Vaultwarden<br/>*arr stack · AdGuard Home · Homepage]
    end

    TD -- HTTP --> TK
    GH[(GitHub<br/>this repo)] -. Flux pulls .-> K8S
    TL -. proxies .-> PVE[Proxmox / TrueNAS / OPNsense / OpenWrt]
    TL -. proxies .-> DMZ
    LAN --> NAS[(TrueNAS volumes)]
    DMZ --> NAS
```

All services are reachable at `https://<service>.ssankur.com`.

- **LAN Traefik** obtains a wildcard `*.ssankur.com` certificate via the Cloudflare DNS-01 challenge, so internal services get valid TLS without being publicly reachable. It also proxies the infrastructure UIs (Proxmox, TrueNAS, OPNsense, OpenWrt, Scrutiny) and the DMZ-hosted admin UIs.
- **DMZ Traefik** uses the HTTP-01 challenge and only routes the services meant to be public. It stays the single internet entry point for the DMZ: it terminates TLS for the Kubernetes-hosted services too and forwards them over plain HTTP to the cluster's ingress at `10.1.4.20`. Old `mirotalk.ssankur.com` links are permanently redirected to `meet.ssankur.com`, keeping the room name.
- Routing is defined with Traefik's **file provider** (inline in each `docker-compose.yaml` via Compose `configs`) rather than container labels, so each proxy's routing table lives in one place. Inside the cluster, routing is defined with standard Kubernetes `Ingress` objects.

### Kubernetes cluster (DMZ)

Three Proxmox VMs run [Talos Linux](https://www.talos.dev/), an immutable, API-managed OS for Kubernetes with no SSH or shell. All three are control-plane nodes with workloads allowed on them, so the cluster is highly available with only three machines.

| Node | Address |
| --- | --- |
| `DMZ-K8s-01` | `10.1.4.11` |
| `DMZ-K8s-02` | `10.1.4.12` |
| `DMZ-K8s-03` | `10.1.4.13` |
| Kubernetes API (shared VIP) | `10.1.4.10` |
| Ingress (MetalLB pool `10.1.4.20`–`10.1.4.29`) | `10.1.4.20` |

- **Nodes:** booted from an [Image Factory](https://factory.talos.dev/) disk image with the QEMU guest agent extension. IPs, hostnames and DNS come from DHCP reservations in OPNsense.
- **API access:** the Kubernetes API is served on a Talos-managed virtual IP (`10.1.4.10`) that moves between control-plane nodes, so it survives the loss of any one node. `talosctl` talks to the node IPs directly.
- **Load balancing:** [MetalLB](https://metallb.io/) in Layer 2 mode hands out IPs from `10.1.4.20`–`10.1.4.29` to `LoadBalancer` Services.
- **Ingress:** [Traefik](https://traefik.io/) runs as a DaemonSet behind `10.1.4.20`. It only serves HTTP, since TLS ends at DMZ Traefik, and it trusts forwarded headers from `10.1.4.2` so apps see the real visitor IP.
- **Management:** `talosctl` and `kubectl` run from my desktop, never from the servers, using per-cluster `talosconfig` and `kubeconfig` files kept outside this repo.

#### GitOps with Flux

[Flux](https://fluxcd.io/) runs in the cluster and reconciles it from `Kubernetes/dmz/` in this repo. It polls the public repo over HTTPS every minute and needs no credentials, so it has read-only access by design. Pushing a change is all it takes to deploy it, and deleting a manifest removes the object from the cluster.

Flux applies the cluster in ordered stages, each one waiting until the previous one is healthy:

| Stage | Path | Contents |
| --- | --- | --- |
| `flux-system` | `Kubernetes/dmz/flux/` | Flux itself and the stage definitions below |
| `metallb` | `Kubernetes/dmz/metallb/` | MetalLB (Helm chart) |
| `infrastructure` | `Kubernetes/dmz/infrastructure/` | MetalLB address pool and Traefik (Helm chart) |
| `apps` | `Kubernetes/dmz/apps/` | The applications |

The only manual step is installing Flux once (`kubectl apply --server-side -k Kubernetes/dmz/flux/flux-system`); from then on Flux keeps itself and everything else in sync with the repo.

## Services

### LAN-Server

| Category | Service | Purpose |
| --- | --- | --- |
| Networking | [Traefik](https://traefik.io/) | Reverse proxy and TLS termination |
| | [AdGuard Home](https://adguard.com/adguard-home.html) | Network-wide DNS and ad blocking (custom patched build) |
| Home automation | [Home Assistant](https://www.home-assistant.io/) | Home automation hub (with HACS) |
| | [ESPHome](https://esphome.io/) | Firmware for ESP-based devices |
| | [Mosquitto](https://mosquitto.org/) | MQTT broker |
| | [Music Assistant](https://music-assistant.io/) | Music library and multi-room playback |
| | [LedFx](https://www.ledfx.app/) | Audio-reactive LED effects |
| | [Piper](https://github.com/rhasspy/piper) / [Wyoming Vosk](https://github.com/rhasspy/wyoming-vosk) | Local text-to-speech and speech-to-text for voice assistants |
| Media management | [Sonarr](https://sonarr.tv/) / [Radarr](https://radarr.video/) | TV and movie management |
| | [Prowlarr](https://prowlarr.com/) | Indexer manager |
| | [Bazarr](https://www.bazarr.media/) | Subtitle management |
| | [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) | Cloudflare challenge solver for indexers |
| Personal data | [Immich](https://immich.app/) | Photo and video backup |
| | [Vaultwarden](https://github.com/dani-garcia/vaultwarden) | Bitwarden-compatible password manager |
| | [Ente Auth](https://ente.io/auth/) | Self-hosted 2FA / TOTP sync |
| | [Radicale](https://radicale.org/) | CalDAV / CardDAV server (custom build) |
| | [Grocy](https://grocy.info/) | Groceries and household management |
| Monitoring & admin | [Homepage](https://gethomepage.dev/) | Dashboard with service widgets |
| | [Gatus](https://gatus.io/) | Uptime and health monitoring (alerts via Gotify) |
| | [Dozzle](https://dozzle.dev/) | Real-time container logs |
| | [Dockhand](https://github.com/fnsys/dockhand) | Docker management UI |
| | [Adminer](https://www.adminer.org/) | Database management |

### DMZ-Server

| Category | Service | Purpose |
| --- | --- | --- |
| Networking | [Traefik](https://traefik.io/) | Public-facing reverse proxy |
| | [Socket Proxy](https://docs.linuxserver.io/images/docker-socket-proxy/) | Read-only Docker API access for monitoring from the LAN (Dockhand, Dozzle, Homepage, Gatus) |
| Media | [Jellyfin](https://jellyfin.org/) | Media streaming |
| | [qBittorrent](https://www.qbittorrent.org/) | Torrent client |
| | qBittorrent (VPN) | Torrent client routed through a WireGuard tunnel |
| Sharing & collaboration | [Gitea](https://about.gitea.com/) | Self-hosted Git |
| | [Pingvin Share](https://github.com/stonith404/pingvin-share) | File sharing |
| | [Jitsi Meet](https://jitsi.org/jitsi-meet/) | Video conferencing at `meet.ssankur.com` (web, Prosody, Jicofo and JVB containers; JWT auth with guest access) |
| | [Nginx](https://nginx.org/) | Static site hosting |
| Notifications | [Gotify](https://gotify.net/) | Push notifications |
| | [Mailrise](https://github.com/YoRyan/mailrise) | SMTP-to-Gotify bridge for devices that only send email alerts (TrueNAS, …) |

### DMZ cluster (Kubernetes)

| Category | Service | Purpose |
| --- | --- | --- |
| GitOps | [Flux](https://fluxcd.io/) | Reconciles the cluster from this repo |
| Networking | [MetalLB](https://metallb.io/) | Layer 2 load balancer IPs for the cluster |
| | [Traefik](https://traefik.io/) | Ingress controller, behind DMZ Traefik |
| Speed tests | [LibreSpeed](https://github.com/librespeed/speedtest) | Network speed testing at `speedtest.ssankur.com` (results database disabled) |
| | [OpenSpeedTest](https://openspeedtest.com/) | Network speed testing at `openspeedtest.ssankur.com` |

## Provisioning with Ansible

Each host has its own playbook under `Ansible/<host>/`, built from a set of shared roles in `Ansible/roles/`. Each playbook lists the roles its host needs and keeps only the tasks unique to that host, so a host can still be rebuilt from a fresh OS install with a single run.

| Playbook | Target | What it does |
| --- | --- | --- |
| `LAN-Server.yml` | LAN-Server | Base system setup, Docker, PipeWire audio, NAS mounts and volumes, restores and starts all services, rclone + Restic backups |
| `DMZ-Server.yml` | DMZ-Server | Base system setup, Docker, NAS mounts and volumes, restores and starts all services |
| `Cloud-Server.yml` | Cloud-Server | Base system setup, tooling, IP forwarding and the WireGuard `wg0` tunnel |
| `Proxmox.yml` | Proxmox | Hostname, timezone and shell config, cron environment, full package upgrade and cleanup, Gotify notification when a reboot is required |

### Roles

| Role | What it does | Used by |
| --- | --- | --- |
| `base` | Hostname (from the inventory name) and `Asia/Dhaka` timezone | All hosts |
| `bash` | Shell config files copied to the user's home | All hosts |
| `repos` | Extra apt repositories and keyrings (Docker, Ookla) | Cloud, LAN, DMZ |
| `packages` | Installs the host's packages | Cloud, LAN, DMZ |
| `user` | Passwordless sudo, group membership, SSH keys and helper scripts | LAN, DMZ |
| `autofs` | autofs maps for the TrueNAS shares, restarting autofs when they change | LAN, DMZ |
| `docker` | Shared network, NFS volumes, Docker Hub login, restoring and starting services | LAN, DMZ |
| `cron` | Cron jobs | LAN, DMZ, Proxmox |

The roles only contain tasks; everything that differs between hosts comes from variables.

### Variables

The inventory (`Ansible/hosts.yml`) puts LAN-Server and DMZ-Server in a `docker_hosts` group, and the roles read their values from `group_vars` and `host_vars`:

| File | Holds |
| --- | --- |
| `group_vars/all/vars.yml` | Packages installed on every host (`packages_all`) |
| `group_vars/docker_hosts/vars.yml` | Settings shared by both Docker hosts: shell files, the Docker repo, the `docker` group, shared cron jobs and packages |
| `host_vars/<host>/vars.yml` | Each host's own packages, repos, groups, cron jobs and Docker volumes |

Lists that are shared between levels use one variable per level (`packages_all`, `packages_group` and `packages`, for example), and the roles join them together, so a host gets the shared items plus its own.

### Rebuilding a Docker host

The LAN-Server and DMZ-Server playbooks take a freshly installed Debian VM to a fully running Docker host:

1. **Base system:** hostname, `Asia/Dhaka` timezone and shell config.
2. **Packages:** Docker CE (with the Compose and Buildx plugins) from Docker's official apt repository, plus the usual admin tooling. LAN-Server also gets PipeWire, rclone and Restic.
3. **User setup:** passwordless sudo for `ssankur`, membership of the `docker` group (and `pipewire` on LAN-Server), SSH keys and helper scripts. This runs after the packages, because those groups only exist once Docker and PipeWire are installed.
4. **Storage:** autofs is configured to mount the TrueNAS shares.
5. **Docker:** the shared `ssankur` network is created, the NFS-backed Docker volumes are created against TrueNAS (`10.1.1.201`, NFS 4.2) and the host logs in to Docker Hub:

   | Host | Volumes |
   | --- | --- |
   | LAN-Server | `TrueNAS` |
   | DMZ-Server | `TrueNAS-RO-Games-Setup`, `TrueNAS-RO-Movies`, `TrueNAS-RO-Shows`, `TrueNAS-RO-Softwares-Operating-Systems`, `TrueNAS-RO-Videos` (read-only), `TrueNAS-RW-Downloads`, `Vault` |

6. **Restore and start services:** every service backup archive in `/mnt/TrueNAS/Docker/<host>/` is extracted into `~/Docker/<service>` (skipped if that folder already exists), then each project is started with `docker compose up`. Because the archives are the backed-up service folders, the `.env` files and `mounts/` data come back with them.
7. **Scheduled jobs:** cron runs the Docker and ethtool scripts at boot, and on LAN-Server a Restic backup runs daily at 07:00.
8. **LAN-Server only:** lingering is enabled for `ssankur` so the user's PipeWire session runs without a login, the PipeWire config is copied (restarting PipeWire whenever it changes) and the rclone config is put in place.

### Running a playbook

The playbooks need these collections:

```bash
ansible-galaxy collection install community.general community.docker ansible.posix
```

Then run the one for the host you want from the `Ansible/` folder, where `ansible.cfg` points Ansible at the inventory and the roles:

```bash
cd Ansible
ansible-playbook LAN-Server/LAN-Server.yml
```

To see what a playbook does without opening every role, `ansible-playbook --list-tasks <playbook>` lists its tasks in order, and `ansible-inventory --host <host>` shows the variables the host ends up with (including secrets, so don't share its output).

Besides the variables in `group_vars` and `host_vars` (see [Secrets](#secrets)), the playbooks copy a number of local files onto the hosts: SSH keys, shell config and history, helper scripts, apt repository definitions and keyrings, autofs maps, PipeWire config, the WireGuard config and the rclone config. These aren't part of this repo, so anyone reusing the playbooks will need to provide their own or remove those tasks.

## Repository structure

```
Ansible/
├── ansible.cfg                 # inventory and roles path
├── hosts.yml                   # inventory
├── group_vars/
│   ├── all/vars.yml
│   └── docker_hosts/vars.yml
├── host_vars/
│   └── <host>/vars.yml
├── roles/
│   └── <role>/tasks/main.yml   # base, bash, repos, packages, user, autofs, docker, cron
├── LAN-Server/
│   └── LAN-Server.yml
├── DMZ-Server/
│   └── DMZ-Server.yml
├── Cloud-Server/
│   └── Cloud-Server.yml
└── Proxmox/
    └── Proxmox.yml
Docker/
├── LAN-Server/
│   └── <service>/
│       ├── docker-compose.yaml
│       └── Dockerfile          # only for custom-built images (adguard-home, radicale)
└── DMZ-Server/
    └── <service>/
        └── docker-compose.yaml
Kubernetes/
└── dmz/                        # one folder per cluster, nothing shared between clusters
    ├── flux/                   # Flux watches this folder
    │   ├── flux-system/        # Flux itself: components, Git source, root Kustomization
    │   └── layers.yaml         # ordered stages: metallb → infrastructure → apps
    ├── metallb/                # MetalLB Helm release
    ├── infrastructure/         # MetalLB address pool, Traefik Helm release
    └── apps/                   # one file per app: Namespace, Deployment, Service, Ingress
Talos/
└── dmz/
    ├── patch-dmz.yaml          # installer image, DHCP, Kubernetes API VIP
    └── patch-dmz-kubenode.yaml # allow workloads and load balancers on control-plane nodes
```

Each service is a self-contained Compose project in its own folder. Persistent data lives in a `./mounts/` directory next to each compose file, and Ansible secrets live in `secrets.yml` files inside `group_vars/` and `host_vars/`; neither is part of this repo.

On the Kubernetes side, each cluster has its own folder under `Kubernetes/` and `Talos/`, and each app is a single manifest file. The Talos folder only holds config patches: the generated machine config, `secrets.yaml`, `talosconfig` and `kubeconfig` contain credentials and are kept outside this repo.

## Conventions

- One playbook per host, one Compose project per service, one folder each.
- Shared Ansible tasks live in roles; host-specific values live in `group_vars` and `host_vars`.
- Secrets are kept out of the repo: `secrets.yml` for Ansible, `.env` for Compose.
- All containers join a shared external Docker network named `ssankur`, so Traefik can reach them by container name. The exception is the DMZ socket proxy, which stays on Docker's default bridge so other DMZ containers can't reach the Docker API.
- Host ports are only published where needed (Traefik, DNS, MQTT, SMTP, Jitsi media over UDP 10000, etc.) and are bound to the host's specific IP rather than `0.0.0.0`.
- Small service configs are embedded inline using Compose `configs:` with `content:`, keeping each service to a single file.
- NAS shares are attached as external NFS Docker volumes (e.g. `TrueNAS`, `Vault`, `TrueNAS-RO-Movies`), created on each host by the `docker` role from the volumes listed in its `host_vars`.
- Timezone is set to `Asia/Dhaka`; LinuxServer.io images run as `PUID/PGID=1000`.
- Kubernetes: stateless services only, each in its own namespace, labelled `app: <name>`, exposed through a Service and an `Ingress` on a named `http` port. Helm charts are installed through Flux `HelmRelease` objects pinned to a minor version range.
- Kubernetes manifests are generated with the `flux`, `kubectl` and `kustomize` CLIs where possible, and written in the same style by hand otherwise.

## Getting started

These files describe my environment, so IPs, domains, users and volume names will need adapting before they're useful elsewhere.

**With Ansible:** run the host's playbook (see [Running a playbook](#running-a-playbook)). It installs Docker, creates the `ssankur` network and NFS volumes, and restores and starts the services from backups.

**By hand**, for a single service on an existing Docker host:

1. Create the shared network on each host:
   ```bash
   docker network create ssankur
   ```
2. Create any external volumes the service needs (see the `volumes:` section in its compose file, or `docker_volumes` in the host's `host_vars`).
3. Provide the required secrets in a `.env` file next to the compose file (see below).
4. Start the reverse proxy first, then the service:
   ```bash
   cd Docker/LAN-Server/traefik && docker compose up -d
   cd ../vaultwarden && docker compose up -d
   ```
5. If the service uses a custom image (`adguard-home`, `radicale`), build it first with `docker build -t ssankur/<service>:latest .` in that folder.

**Kubernetes (DMZ cluster)**, from a desktop with `talosctl`, `kubectl` and `flux` installed:

1. Create three Proxmox VMs from a Talos Image Factory disk image, with DHCP reservations for their MACs.
2. Generate the machine config with the cluster's secrets and the patches in `Talos/dmz/`:
   ```bash
   talosctl gen config dmz https://10.1.4.10:6443 --with-secrets secrets.yaml \
     --config-patch @Talos/dmz/patch-dmz.yaml --output-types controlplane,talosconfig
   talosctl machineconfig patch controlplane.yaml \
     --patch @Talos/dmz/patch-dmz-kubenode.yaml -o controlplane-patched.yaml
   mv controlplane-patched.yaml controlplane.yaml
   ```
   The second patch runs separately because `gen config` applies patches before it adds the default control-plane labels and taints that this patch removes.
3. Apply it to each node, bootstrap etcd on one node, and fetch a kubeconfig:
   ```bash
   talosctl apply-config --insecure -n <node-ip> --file controlplane.yaml
   talosctl bootstrap -n 10.1.4.11
   talosctl kubeconfig -n 10.1.4.11 ./kubeconfig
   ```
4. Install Flux once; it deploys everything else from the repo:
   ```bash
   kubectl apply --server-side -k Kubernetes/dmz/flux/flux-system
   ```

## Secrets

No secrets are committed. Both halves of the repo reference them as placeholders and load the values from local files.

**Docker Compose** files use `${VARIABLE}` placeholders, read from a `.env` file in each service directory, for example:

| Service | Variables |
| --- | --- |
| traefik (LAN) | `CF_DNS_API_TOKEN` |
| qbittorrent-vpn | `PRIVATE_KEY`, `PUBLIC_KEY`, `VPN_SERVER_IP` |
| immich, ente | `DB_PASSWORD` |
| jitsi-meet | `JICOFO_AUTH_PASSWORD`, `JVB_AUTH_PASSWORD`, `JWT_APP_SECRET` |
| mailrise | `SMTP_PASSWORD`, `GOTIFY_TOKEN_*` |
| homepage | API keys / passwords for each dashboard widget |

**Ansible** playbooks use `{{ variable }}` placeholders. The secret values live in `secrets.yml` files next to the `vars.yml` files, which Ansible loads automatically. They only exist on the machine that runs the playbooks:

| File | Variables |
| --- | --- |
| `group_vars/docker_hosts/secrets.yml` | `ansible_password`, `ansible_become_password` |
| `host_vars/LAN-Server/secrets.yml`, `host_vars/DMZ-Server/secrets.yml` | `docker_pat` (Docker Hub personal access token) |
| `host_vars/Proxmox/secrets.yml` | `gotify_token` (for the reboot-required notification) |

`.env` files, Ansible `secrets.yml` files and `mounts/` data are never on my desktop or in this repo (see [Workflow](#workflow)).

**Kubernetes:** the cluster's Talos secrets (`secrets.yaml`), the generated machine config and the admin `talosconfig` and `kubeconfig` live in a local folder on my desktop, one per cluster, outside this repo. The apps currently deployed need no secrets, and Flux reads this public repo without credentials.

## Workflow

Changes are made in a local clone on my desktop and pushed here, and that clone is always identical to this repo; the servers never push to it. Playbooks are currently run by hand, and the Docker hosts get their services restored from the backups on TrueNAS rather than from this repo.

The **DMZ Kubernetes cluster** is already GitOps-managed: Flux pulls `Kubernetes/dmz/` from this repo and applies every change automatically. `talosctl` and `kubectl` are only run from my desktop, for node-level work such as upgrades.

The plan is to move the Docker side to the same model, with variables, secrets and persistent data staying local to each host:

- **Ansible:** host configuration is applied automatically from this repo when a playbook changes, instead of being run by hand.
- **Docker Compose:** each server pulls its own folder (`Docker/LAN-Server` or `Docker/DMZ-Server`) and redeploys from this repo.

## Roadmap

The goal is to manage the whole lab as code, from the VMs up to the apps:

- **Ansible:** provisioning playbooks for every host are in; next is applying them GitOps-style.
- **Terraform:** I'll start using Terraform to define the Proxmox VM configurations, so the VMs themselves are reproducible.
- **Kubernetes:** Stateless services move to Talos Linux Kubernetes clusters, one in the DMZ and later one in the LAN, while stateful services (databases, media, personal data) stay on Docker Compose. The speed tests were the first services moved.
- **GitOps with Flux:** Each cluster is reconciled from its own folder in this repo by Flux, so pushing a change here is all it takes to deploy it.

### Status / to do

- [x] **Ansible:** upload server provisioning playbooks
- [x] **Ansible:** refactor the playbooks into shared roles with `group_vars` and `host_vars`
- [x] **Kubernetes (DMZ):** 3-node Talos Linux cluster, all nodes control plane with workloads enabled
- [x] **Flux:** GitOps deployments for the DMZ cluster
- [x] **Kubernetes (DMZ):** migrate LibreSpeed and OpenSpeedTest from DMZ-Server
- [ ] **Kubernetes (DMZ):** migrate the remaining stateless DMZ services
- [ ] **Kubernetes (LAN):** set up a separate LAN cluster and migrate stateless LAN services to it
- [ ] **GitOps (Ansible):** playbooks applied automatically from this repo
- [ ] **GitOps (Compose):** servers pulling and deploying from this repo automatically
- [ ] **Terraform:** define the Proxmox VM configurations (including the Talos nodes) as code
- [ ] Documentation for the Proxmox, TrueNAS, OPNsense and OpenWrt side of the lab
- [ ] Network diagram and firewall rules between the VLANs
- [ ] Backup and restore notes

## Disclaimer

This repository reflects my personal setup and is shared for reference. Use anything here at your own risk, and review each configuration before deploying it in your own environment.
