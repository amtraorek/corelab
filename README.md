# CoreLab

> Infraestructura personal de homelab — Proxmox, servicios autoalojados, monitorización y seguridad.

> **Estado:** 🟢 Activo · desarrollo continuo · [Estado en directo](https://uptime.amtraorek.es/status/infraestructura)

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
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)

---

## Descripción

CoreLab es mi homelab personal. Lo monté sobre Proxmox VE para practicar administración de sistemas, redes y almacenamiento con servicios que uso en casa. Aquí documento cómo los he desplegado, los problemas que he encontrado y las decisiones que he tomado.

La monitorización de seguridad con Wazuh y las investigaciones de Threat Hunting las documento por separado en [SecOps Lab](https://github.com/amtraorek/secops-lab).

---

## Índice

- [Hardware](#hardware)
- [Infraestructura](#infraestructura)
- [Arquitectura](#arquitectura)
- [Servicios desplegados](#servicios-desplegados)
- [Monitorización externa](#monitorización-externa)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Roadmap](#roadmap)

---

## Hardware

[Detalles del hardware y por qué lo elegí](docs/architecture/hardware.md).

| Componente | Detalle |
|---|---|
| **Equipo** | HP ProDesk 600 G4 Mini |
| **CPU** | Intel Core i7-8700T (6 núcleos / 12 hilos) |
| **RAM** | 32 GB DDR4 3200MHz (2x16GB Dual Channel) |
| **Almacenamiento Principal** | 512 GB NVMe Micron PCIe 3x4 |
| **Almacenamiento secundario** | 500 GB SSD Goldenfir + 480 GB SSD Netac |
| **Hipervisor** | Proxmox VE 9.3.1 |

<p align="center">
  <img src="screenshots/hardware/prodesk-exterior.png" alt="Exterior del HP ProDesk" width="32%" />
  <img src="screenshots/hardware/interior-prodesk.png" alt="Interior del HP ProDesk" width="32%" />
  <img src="screenshots/hardware/discos-duros-prodesk.png" alt="Discos del HP ProDesk" width="32%" />
</p>

![Resumen de CPU, memoria y almacenamiento del nodo server en Proxmox VE 9.3.1](screenshots/hardware/proxmox-overview.png)
*Uso de CPU, memoria y disco del nodo `server` en Proxmox VE 9.3.1.*

---

## Infraestructura

- **1 nodo Proxmox VE**
- **13 contenedores LXC**
- **3 máquinas virtuales**
- **17 servicios documentados**
- **2 pools de almacenamiento (storage y backup)**
- **Backups diarios mediante Proxmox Backup Server**

![Servicios de CoreLab en Proxmox](screenshots/hardware/proxmox-services.png)
*Servicios del homelab en el hipervisor.*

---

## Arquitectura

[![Arquitectura de CoreLab con monitorización externa y acceso interno a ProxMenux](screenshots/network/corelab-diagram-version4.1.png)](screenshots/network/corelab-diagram-version4.1.png)
*Arquitectura del homelab y monitorización externa · Versión 4.1 · 15/12/2026.*

AdGuard Home y BIND9 resuelven el dominio interno `traore.home`. Nginx Proxy
Manager da acceso a los servicios internos mediante HTTPS con un certificado
wildcard autofirmado.

**ProxMenux Monitor** se ejecuta en el **host de virtualización** `server` del
diagrama. Nginx Proxy Manager recibe las peticiones a `https://menu.traore.home`
y las reenvía a `http://192.168.1.90:8008`. [Ficha de ProxMenux](docs/services/proxmenux.md).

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
| [Uptime Kuma](docs/services/uptime-kuma.md) | Monitorización externa de disponibilidad | ✅ |
| [Vaultwarden](docs/services/vaultwarden.md) | Gestor de contraseñas autoalojado | ✅ |
| [Prometheus + Grafana](docs/services/prometheus-grafana.md) | Monitorización de métricas y dashboards | ✅ |
| [ProxMenux](docs/services/proxmenux.md) | Administración y monitorización del nodo Proxmox VE | ✅ |
| [Speedtest Tracker](docs/services/speedtest.md) | Monitorización de velocidad de red | ✅ |
| [OpenMediaVault](docs/services/openmediavault.md) | Almacenamiento NAS centralizado (SMB/NFS) | ✅ |
| [Immich](docs/services/immich.md) | Gestión y copia de seguridad de fotografías | ✅ |
| [Nextcloud](docs/services/nextcloud.md) | Almacenamiento y sincronización de archivos | ✅ |
| [Proxmox Backup Server](docs/services/proxmox-backup-server.md) | Backups incrementales con deduplicación | ✅ |
| [Homarr](docs/services/homarr.md) | Panel de inicio centralizado | ✅ |
| [ntfy](docs/services/ntfy.md) | Notificaciones push | ✅ |

Cada servicio tiene su propia ficha en [`docs/services/`](docs/services/).
Los VMID y las direcciones del homelab se recogen en el
[inventario de CoreLab](docs/architecture/network.md#esquema-de-ips).

[![Vista General de ProxMenux Monitor con las métricas del nodo server](screenshots/proxmenux/panel-general.png)](docs/services/proxmenux.md#verificación)
*ProxMenux Monitor muestra el historial de CPU y RAM, la temperatura y las VM y LXC activos.*

## Monitorización externa

Uptime Kuma se ejecuta en una VM de Google Cloud y comprueba los servicios
privados por Tailscale. Así puede avisar por Telegram si el homelab pierde
conectividad. Cloudflare Access protege el panel de administración.

[![Página pública de estado supervisada por Uptime Kuma](screenshots/uptime-kuma/estado-publico.png)](https://uptime.amtraorek.es/status/infraestructura)
*Vista pública del estado de CoreLab, Red y Gestión, SecopsLab y VPN.*

[Ver la página pública de estado](https://uptime.amtraorek.es/status/infraestructura)

[Documentación del despliegue de Uptime Kuma](docs/services/uptime-kuma.md)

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
│       ├── proxmenux.md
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
│   ├── proxmenux/
│   ├── immich/
│   ├── nextcloud/
│   ├── openmediavault/
│   ├── proxmox-backup-server/
│   ├── tailscale/
│   ├── opnsense/
│   ├── wireguard/
│   ├── speedtest/
│   ├── ntfy/
│   └── homarr/
└── LICENSE
```

---

## Roadmap

Siguientes pasos a implementar:


- [ ] Automatizar la configuración y administración de la infraestructura con **Ansible**.
- [ ] Implementar copias de seguridad en la nube.

---

<div align="center">

**Última actualización:** 25/12/2026

---

### Author

**Amadou Traore Keita**

ASIR Student / SMR Technician · IT Infrastructure · Systems Administration

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amtraorek-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amtraorek/) [![Email](https://img.shields.io/badge/Email-amtraorek-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amtraorek@gmail.com) [![Estado de CoreLab](https://img.shields.io/badge/Estado_de_CoreLab-25804F?style=flat&logo=uptimekuma&logoColor=white)](https://uptime.amtraorek.es/status/infraestructura) [![Web](https://img.shields.io/badge/Web-amtraorek.es-121821?style=flat)](https://www.amtraorek.es/)

</div>
