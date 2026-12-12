# OPNsense Firewall & Gateway

## Descripción

OPNsense actúa como el cortafuegos perimetral, router inter-VLAN y centro de políticas de seguridad del homelab. Se encarga de segmentar los diferentes entornos de red (servicios productivos, herramientas de seguridad, laboratorios aislados, accesos remotos y gestión), aplicar filtrado estricto entre zonas y resolver el enrutamiento hacia el proxy inverso (Nginx Proxy Manager) mediante reglas de NAT avanzadas.

## Objetivo

Superar las limitaciones del router del ISP y abandonar la red plana doméstica con los siguientes propósitos:

1. **Segmentación por Zonas de Confianza:** Aislar servicios de producción respecto a laboratorios de pruebas y herramientas de monitorización o pentesting mediante VLANs dedicadas.
2. **Defensa perimetral y filtrado inter-VLAN:** Inspeccionar y restringir el tráfico que fluye entre subredes (por ejemplo, evitar que la zona de Labs alcance la zona de Management o CoreLab).
3. **Gestión centralizada de NAT y Hairpinning:** Redirigir el tráfico web entrante y corregir problemas de asimetría de rutas en las peticiones internas mediante NAT Reflection.

## Integración en la infraestructura

OPNsense se ejecuta sobre Proxmox VE con arquitectura multizona conectando la interfaz WAN física con los diferentes bridges y tags de VLAN (`vmbr1`):

- **WAN (`vtnet0`):** Conectada a la red del router doméstico (`192.168.1.100/24`), puerta de enlace `192.168.1.1`.
- **VLAN 10 — CoreLab (`10.10.10.1/24`):** Servicios de producción (DNS, Proxy, Almacenamiento, Cloud).
- **VLAN 20 — Seguridad (`10.10.20.1/24`):** Herramientas de análisis, SIEM y monitorización de seguridad.
- **VLAN 30 — Labs (`10.10.30.1/24`):** Entornos de testing, pruebas de pentesting y aplicaciones experimentales aisladas.
- **VLAN 40 — VPN (`10.10.40.1/24`):** Segmento de clientes y túneles de acceso remoto (WireGuard / Tailscale).
- **Red de Gestión / Management (`192.168.1.0/24`):** Acceso administrativo a interfaces críticas (Host Proxmox VE, PBS y consola de OPNsense).

```text
               Internet / Router ISP (192.168.1.1)
                                │
                                ▼
                   [WAN: 192.168.1.100] OPNsense
                                │
         ┌──────────────────────┼──────────────────────┬──────────────────────┐
         ▼                      ▼                      ▼                      ▼
VLAN 10: CoreLab       VLAN 20: Seguridad      VLAN 30: Labs          VLAN 40: VPN
(10.10.10.1/24)        (10.10.20.1/24)        (10.10.30.1/24)        (10.10.40.1/24)
- AdGuard (10.3)       - SIEM / Wazuh         - Pentest01            - WireGuard
- BIND9 (10.4)         - IDS/IPS              - App-download         - Tailscale
- NPM (10.5)           - Analítica logs       - Web-apps             - Clientes VPN
- NAS OMV (10.2)
         │
         └──────────────────────► Red Management (192.168.1.0/24)
                                  - Proxmox VE (192.168.1.90)
                                  - Proxmox Backup Server
                                  - OPNsense WAN/GUI