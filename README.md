# CoreLab

> Infraestructura personal de homelab — Proxmox, servicios autoalojados, monitorización y seguridad.

> **Estado:** 🟢 Activo — 16/16 servicios operativos · desarrollo continuo

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat&logo=proxmox&logoColor=white)
![AdGuard Home](https://img.shields.io/badge/AdGuard_Home-68BC71?style=flat&logo=adguard&logoColor=white)
![BIND9](https://img.shields.io/badge/BIND9-CB2D2D?style=flat)
![NPM](https://img.shields.io/badge/Nginx_Proxy_Manager-269639?style=flat&logo=nginxproxymanager&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat&logo=wireguard&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat&logo=tailscale&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=flat&logo=opnsense&logoColor=white)
![Uptime Kuma](https://img.shields.io/badge/Uptime_Kuma-5CDD8B?style=flat&logo=uptimekuma&logoColor=white)
![Vaultwarden](https://img.shields.io/badge/Vaultwarden-175DDC?style=flat&logo=vaultwarden&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Speedtest Tracker](https://img.shields.io/badge/Speedtest_Tracker-2E8B57?style=flat&logo=speedtest&logoColor=white)
![OpenMediaVault](https://img.shields.io/badge/OpenMediaVault-13BEF9?style=flat&logo=openmediavault&logoColor=white)
![Immich](https://img.shields.io/badge/Immich-4250AF?style=flat&logo=immich&logoColor=white)
![Nextcloud](https://img.shields.io/badge/Nextcloud-0082C9?style=flat&logo=nextcloud&logoColor=white)
![Proxmox Backup Server](https://img.shields.io/badge/Proxmox_Backup_Server-E57000?style=flat&logo=proxmox&logoColor=white)
![Homarr](https://img.shields.io/badge/Homarr-0F0F0F?style=flat&logo=homarr&logoColor=white)
![ntfy](https://img.shields.io/badge/ntfy-478FCF?style=flat&logo=ntfy&logoColor=white)
---

## Descripción

CoreLab es mi homelab personal, donde diseño, despliego y mantengo una infraestructura self-hosted sobre mi propio hardware. Su objetivo es construir un entorno real para aprender y experimentar con administración de sistemas, redes, monitorización y seguridad, documentando cada decisión técnica y la integración de todos los servicios.


---

## Índice

- [Hardware](#hardware)
- [Arquitectura](#arquitectura)
- [Servicios desplegados](#servicios-desplegados)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Roadmap](#roadmap)

---

## Hardware

| Componente | Detalle |
|---|---|
| **Equipo** | HP ProDesk 600 G4 Mini |
| **CPU** | Intel Core i7-8700T (6 núcleos / 12 hilos) |
| **RAM** | 32 GB DDR4 3200MHz (2x16GB Dual Channel) |
| **Almacenamiento Principal** | 512 GB NVMe Micron PCIe 3x4 |
| **Almacenamiento secundario** | 500 GB SSD Goldenfir + 480 GB SSD Netac |
| **Hipervisor** | Proxmox VE 9.2 |

<p align="center">
  <img src="screenshots/hardware/prodesk-exterior.png" width="32%" />
  <img src="screenshots/hardware/interior-prodesk.png" width="32%" />
    <img src="screenshots/hardware/discos-duros-prodesk.png" width="32%" />
</p>



![Resumen Proxmox](screenshots/hardware/proxmox-overview.png)
*Resumen del hipervisor*

---
## Infraestructura


- **1 nodo Proxmox VE**
- **13 contenedores LXC**
- **3 máquinas virtuales**
- **16 servicios desplegados** (16 operativos)
- **2 pools de almacenamiento (storage y backup)**
- **Backups diarios mediante Proxmox Backup Server**

![Resumen Proxmox](screenshots/hardware/proxmox-services.png)
>Resumen del hipervisor
---

## Arquitectura

![Diagrama](screenshots/network/corelab-diagram-version3.png)
>Estado Actual

Todos los servicios están detrás de un dominio interno (`traore.home`) con
certificado wildcard autofirmado, resuelto localmente mediante AdGuard Home +
BIND9 y expuestos mediante Nginx Proxy Manager con HTTPS forzado.

Más detalle en [`docs/architecture/network.md`](docs/architecture/network.md).

---

## Servicios desplegados

| Servicio | Función | Estado |
|---|---|---|
| [AdGuard Home](docs/services/adguard.md) | DNS y bloqueo de publicidad/trackers | ✅ |
| [BIND9](docs/services/bind9.md) | Resolución DNS interna (`traore.home`) | ✅ |
| [Nginx Proxy Manager](docs/services/nginx-proxy-manager.md) | Proxy inverso y gestión de HTTPS | ✅ |
| [WireGuard](docs/services/wireguard.md) | VPN de acceso remoto principal | ✅ |
| [Tailscale](docs/services/tailscale.md) | VPN mesh de contingencia | ✅ |
| [OPNsense](docs/services/opnsense.md) | Firewall y router inter-VLAN | ✅ |
| [Uptime Kuma](docs/services/uptime-kuma.md) | Monitorización de disponibilidad | ✅ |
| [Vaultwarden](docs/services/vaultwarden.md) | Gestor de contraseñas autoalojado | ✅ |
| [Prometheus + Grafana](docs/services/prometheus-grafana.md) | Monitorización de métricas y dashboards | ✅ |
| [Speedtest Tracker](docs/services/speedtest.md) | Monitorización de velocidad de red | ✅ |
| [OpenMediaVault](docs/services/openmediavault.md) | Almacenamiento NAS centralizado (SMB/NFS) | ✅ |
| [Immich](docs/services/immich.md) | Gestión y copia de seguridad de fotografías | ✅ |
| [Nextcloud](docs/services/nextcloud.md) | Almacenamiento y sincronización de archivos | ✅ |
| [Proxmox Backup Server](docs/services/proxmox-backup-server.md) | Backups incrementales con deduplicación | ✅ |
| [Homarr](docs/services/homarr.md) | Panel de inicio centralizado | ✅ |
| [ntfy](docs/services/ntfy.md) | Notificaciones push | ✅ |

Cada servicio tiene su propia documentación en [`docs/services/`](docs/services/),
explicando por qué se eligió, cómo se integra con el resto del laboratorio, y
la utilidad dentro de la infraestructura.

> **Reparto por pools:** 12 servicios en `Corelab`, 2 en `Management` (OPNsense y PBS) y 2 en `VPN` (WireGuard y Tailscale).

---

## Estructura del repositorio

```text
CoreLab/
├── README.md
├── docs/
│   ├── architecture/
│   │   ├── network.md
│   │   └── hardware.md
│   └── services/
│       ├── adguard.md
│       ├── bind9.md
│       ├── nginx-proxy-manager.md
│       ├── uptime-kuma.md
│       ├── vaultwarden.md
│       ├── prometheus-grafana.md
│       ├── immich.md
│       ├── nextcloud.md
│       ├── openmediavault.md
│       ├── proxmox-backup-server.md
│       ├── tailscale.md
│       ├── opnsense.md
│       ├── wireguard.md
│       ├── speedtest.md
│       ├── ntfy.md
│       └── homarr.md
├── screenshots/
│   ├── hardware/
│   ├── network/
│   ├── adguard/
│   ├── bind9/
│   ├── nginx-proxy-manager/
│   ├── uptime-kuma/
│   ├── vaultwarden/
│   ├── prometheus-grafana/
│   ├── immich/
│   ├── nextcloud/
│   ├── openmediavault/
│   ├── proxmox-backup-server/
│   ├── tailscale/
│   ├── opnsense/
│   └── speedtest/
└── LICENSE
```

---

## Roadmap
 
### Red y acceso
- [x] AdGuard Home
- [x] BIND9 — DNS interno (`traore.home`)
- [x] Nginx Proxy Manager
- [x] WireGuard — VPN
- [x] Tailscale — VPN (contingencia)
- [x] OPNsense — Firewall y Router
### Identidad y seguridad
- [x] Vaultwarden
### Monitorización
- [x] Uptime Kuma
- [x] Prometheus + Grafana
- [x] Speedtest Tracker
- [x] Ntfy
### Almacenamiento y multimedia
- [x] OpenMediaVault
- [x] Nextcloud
- [x] Immich
- [x] Proxmox Backup Server
### Paneles
- [x] Homarr


---

<div align="center">

**Última actualización:** 12/12/2026

---

### Author

**Amadou Traore Keita**

ASIR Student / SMR Technician · IT Infrastructure · Systems Administration

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amtraorek-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amtraorek/) [![Email](https://img.shields.io/badge/Email-amtraorek-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amtraorek@gmail.com)

</div>
