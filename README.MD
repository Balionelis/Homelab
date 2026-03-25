# My Homelab

Welcome to my homelab repository! This is where I document my personal infrastructure setup, experiments, and learning journey in systems administration and virtualization.

## Table of Contents

- [Hardware](#hardware)
- [Infrastructure](#infrastructure)
- [Services & Applications](#services--applications)

## Hardware

### Primary Server - "vm-factory"

| Component | Specification |
|-----------|---------------|
| **Model** | Lenovo ThinkStation P520c |
| **OS** | Proxmox VE 9.0.5 |
| **CPU** | Intel Xeon W-2125 (8 cores @ 4.50 GHz) |
| **RAM** | 32 GB DDR4 |
| **GPU** | NVIDIA Quadro P620 |

Main virtualization host running all primary services and VMs.

### Secondary Server - "zeus"

| Component | Specification |
|-----------|---------------|
| **Model** | Intel NUC6CAYH |
| **OS** | Red Hat Enterprise Linux 9.6 (Plow) |
| **CPU** | Intel Celeron J3455 (4 cores @ 2.30 GHz) |
| **RAM** | 8 GB |
| **GPU** | Intel HD Graphics 500 |

Handles my home automation, DNS filtering, and lightweight services.

## Infrastructure

### Proxmox Virtual Machines

| VM Name | Type | OS | Purpose |
|---------|------|----|---------| 
| **Docker Host** | VM | Debian | Container orchestration |
| **TrueNAS** | VM | TrueNAS | Network-attached storage (2x 2TB WD Red, 4TB total) |
| **PufferPanel** | VM | Debian | Game server management |

## Services & Applications

### Docker Host (Proxmox VM)

#### Media Management Stack
- **Jellyfin** - Media server
- **Jellyseerr** - Media request management
- **Jellystat** - Jellyfin analytics
- **Seerr** - Media requests
- **Sonarr** - TV show manager
- **Radarr** - Movie manager
- **Lidarr** - Music manager
- **Bazarr** - Subtitle management
- **Prowlarr** - Indexer manager
- **qBittorrent** - Torrent client (via VPN)
- **Tdarr** - Media transcoding

#### Productivity
- **Zipline** - Screenshot and file sharing
- **Portainer** - Container management GUI

#### Photo Management
- **Immich** - Photo and video backup with ML
  - Server
  - Machine Learning service
  - PostgreSQL database
  - Redis cache

#### Infrastructure & Utilities
- **Nginx Proxy Manager** - Reverse proxy with SSL
- **Gluetun** - VPN client for container networking
- **FlareSolverr** - Cloudflare bypass proxy
- **Watchtower** - Automated container updates

### Zeus (Intel NUC)

#### Home Automation
- **Home Assistant** - Smart home automation
- **Navidrome** - Music streaming
- **AdGuard Home** - Network-wide ad blocking and DNS

## Statistics

- **Total VMs/LXC:** 3
- **Total Docker Containers:** 27 (23 on Docker Host + 4 on Zeus)
- **Storage Capacity:** 5TB = 4TB (TrueNAS) + 1TB (DockerVM)
- **Platforms:** Proxmox VE, RHEL 9.6, Debian
