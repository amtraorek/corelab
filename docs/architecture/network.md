# Arquitectura de red — CoreLab

El laboratorio se ejecuta en el [HP ProDesk de CoreLab](hardware.md).

## Diagrama

```mermaid
flowchart TD
    ADMIN["Administrador"] --> ACCESS["Cloudflare Access"]
    VISITAS["Visitantes"] -->|página de estado| TUNNEL["Cloudflare Tunnel"]
    ACCESS -->|panel de administración| TUNNEL
    TUNNEL --> CONECTOR

    subgraph CLOUD["Google Cloud Compute Engine · corelab-monitor"]
        CONECTOR["cloudflared"] --> KUMA["Uptime Kuma"]
    end

    KUMA -->|comprobaciones privadas| TS["Tailscale"]
    KUMA -->|alertas de caída y recuperación| TG["Telegram"]

    subgraph CASA["Homelab · Proxmox VE"]
        ROUTER["Router Huawei"] --> FW["OPNsense"]
        TSROUTER["Router de subred Tailscale · VLAN 40"] --> FW
        FW --> SERVICIOS["VLAN internas y servicios de CoreLab"]
        SERVICIOS --> DNS["AdGuard Home y BIND9"]
        SERVICIOS --> NPM["Nginx Proxy Manager y aplicaciones internas"]
        NPM -->|HTTP al puerto 8008| MENU["ProxMenux Monitor en el host server · 192.168.1.90"]
    end

    TS --> TSROUTER
    INTERNO["Cliente interno"] -->|HTTPS a menu.traore.home| NPM
```

El túnel publica el panel y la página de estado desde Google Cloud. Las
comprobaciones salen de la VM y llegan al homelab por Tailscale. Así, la VM
puede enviar alertas aunque se interrumpa la conexión doméstica.

[Diagrama general de CoreLab (versión 4.1)](../../screenshots/network/corelab-diagram-version4.1.png).

Versiones anteriores del diagrama general.

- [Versión 4 · 13/12/2026](../../screenshots/network/corelab-diagram-version4.png).
- [Versión 3](../../screenshots/network/corelab-diagram-version3.png).

## Segmentación

| Segmento | VLAN | Red | Puerta de enlace |
|---|---|---|---|
| Red de acceso (Huawei BE3) | — | 192.168.1.0/24 | 192.168.1.1 |
| LAN de OPNsense (sin etiquetar) | — | 10.10.99.0/24 | 10.10.99.1 |
| Corelab (servidores) | 10 | 10.10.10.0/24 | 10.10.10.1 |
| SOC | 20 | 10.10.20.0/24 | 10.10.20.1 |
| Labs | 30 | 10.10.30.0/24 | 10.10.30.1 |
| VPN | 40 | 10.10.40.0/24 | 10.10.40.1 |
| Management | 100 | 10.10.100.0/24 | 10.10.100.1 |

- **OPNsense** (VMID 1001) es el firewall y la puerta de enlace de cada
  segmento; las VLANs llegan al nodo Proxmox mediante *trunk* 802.1Q sobre
  `vmbr1`.
- La **WAN de OPNsense** (`192.168.1.100/24`) cuelga de la red del router
  Huawei (`192.168.1.1`), que mantiene el enlace con Internet (doble NAT).
- **DNS forzado:** OPNsense redirige las consultas DNS convencionales
  (TCP/UDP 53) hacia AdGuard Home (`10.10.10.3`). Esta regla no cubre por sí sola el DNS cifrado (DoH/DoT).
- El 24/12/2026 corregí el aislamiento IPv4 de la VLAN 30. Desactivé las reglas flotantes de SSH e ICMP que interferían con las reglas de la VLAN y comprobé el bloqueo hacia CoreLab, el acceso al manager Wazuh y la salida a Internet. La investigación y las capturas están en [SecOps Lab](https://github.com/amtraorek/secops-lab). Queda pendiente comprobar IPv6.

## Esquema de IPs

| Dispositivo / Contenedor | ID | IP | Función |
|---|---|---|---|
| Router Huawei BE3 | — | 192.168.1.1 | Puerta de enlace y acceso a Internet |
| OPNsense | VM 1001 | 192.168.1.100 | Firewall, gateways de las VLANs y NAT |
| Proxmox Node - server | — | 192.168.1.90 | Host de virtualización |
| Proxmox Backup Server | VM 1003 | 192.168.1.109 | Copias de seguridad |
| NAS (OpenMediaVault) | VM 102 | 10.10.10.2 | Almacenamiento |
| AdGuard Home | LXC 103 | 10.10.10.3 | DNS + filtrado de publicidad y trackers |
| BIND9 | LXC 104 | 10.10.10.4 | Resolución DNS interna |
| Nginx Proxy Manager | LXC 105 | 10.10.10.5 | Proxy inverso + certificados TLS |
| Vaultwarden | LXC 106 | 10.10.10.6 | Gestor de contraseñas |
| Nextcloud | LXC 107 | 10.10.10.7 | Nube privada de archivos |
| Immich | LXC 108 | 10.10.10.8 | Gestión de fotos y vídeos |
| Uptime Kuma local (referencia histórica) | LXC 109 | 10.10.10.9 | Despliegue documentado antes de la monitorización externa |
| Prometheus + Grafana | LXC 110 | 10.10.10.10 | Métricas y dashboards |
| Homarr | LXC 111 | 10.10.10.11 | Dashboard de servicios |
| Speedtest | LXC 112 | 10.10.10.12 | Medición de velocidad |
| ntfy | LXC 113 | 10.10.10.13 | Notificaciones push |
| vpn-wireguard | LXC 402 | 10.10.40.2 | VPN de acceso remoto (wg-easy) |
| vpn-tailscale | LXC 403 | 10.10.40.3 | VPN de contingencia (Tailscale) |

## Acceso remoto

- **WireGuard (wg-easy, LXC 402 `vpn-wireguard`):** los clientes reciben IPs
  de `10.8.0.0/24` y enrutan el tráfico completo (*full tunnel*) con DNS
  `10.10.10.3`. El endpoint usa el DDNS `traore.duckdns.org:51820` (cron cada
  5 min en el propio contenedor): el Huawei reenvía el UDP 51820 a OPNsense,
  que mediante NAT *hairpin* lo entrega a `10.10.40.2`. La UI de gestión se
  publica solo en red interna como `wg.traore.home` (NPM →
  `10.10.40.2:51821`). Más detalle en
  [wireguard.md](../services/wireguard.md).
- **Tailscale (LXC 403 `vpn-tailscale`):** VPN de contingencia que actúa como
  *subnet router*, anunciando `10.10.0.0/16` y `192.168.1.0/24` a la red de
  Tailscale. Más detalle en [tailscale.md](../services/tailscale.md).
- En la configuración documentada del Huawei aparecen **UDP 51820** para WireGuard y **TCP 8443** para la GUI de OPNsense. Tengo pendiente revisar si sigue existiendo el reenvío 8443; la administración del firewall debe quedar limitada a la red de gestión o a la VPN. Uptime Kuma se publica desde Google Cloud, sin necesitar un reenvío en el router de casa.

## Resolución DNS interna

- Dominio local: `*.traore.home`.
- **AdGuard Home** (`10.10.10.3`) es el DNS principal de la red: filtra
  publicidad y trackers, y deriva la zona interna a BIND9:

```yaml
# /opt/AdGuardHome/AdGuardHome.yaml
upstream_dns:
  - 94.140.14.14                # AdGuard DNS (Internet)
  - '[/traore.home/]10.10.10.4' # zona interna → BIND9
```

- **BIND9** (`10.10.10.4`) resuelve los nombres de `traore.home`. Los
  nombres de las aplicaciones internas publicadas por Nginx Proxy Manager
  apuntan a la entrada del proxy (`192.168.1.100`):

```zone
; /etc/bind/db.traore.home (extracto)
@       IN  SOA  ns.traore.home. sysadmin.traore.home. ( 20261008 ... )
@       IN  NS   ns.traore.home.
ns      IN  A    10.10.10.4
router  IN  A    192.168.1.1    # Huawei BE3
server  IN  A    192.168.1.100  # Proxmox vía NPM
wg      IN  A    192.168.1.100  # UI de WireGuard vía NPM
menu    IN  A    192.168.1.100  # ProxMenux Monitor vía NPM
```

- En este extracto, el DNS público es [AdGuard DNS](https://adguard-dns.io/es/public-dns.html) (`94.140.14.14`), no Quad9. Me falta confirmar el resolver que uso actualmente en AdGuard Home. La zona
  completa y la configuración de AdGuard se documentan en
  [bind9.md](../services/bind9.md) y [adguard.md](../services/adguard.md).

## Certificados TLS

- **CA propia creada manualmente** para el laboratorio: con un certificado
  propio no hace falta depender del DNS dinámico ni de emisores externos, y
  todo queda centralizado en el servidor local sin exponer puertos
  innecesarios.
- **Certificado wildcard para `*.traore.home`**, gestionado y renovado desde
  Nginx Proxy Manager (creado el 04/07/2026, caduca el 03/07/2027):

![Certificado wildcard en Nginx Proxy Manager](../../screenshots/nginx-proxy-manager/nginx-certificates.png)

- **HTTPS forzado** y soporte **WebSockets** activados en todos los hosts
  proxy publicados.

## Monitorización de la red

- **Métricas internas:** [Prometheus y Grafana](../services/prometheus-grafana.md)
  se ejecutan en el LXC 110. Recogen y muestran métricas de los destinos
  configurados en Prometheus.
- **Estado del hipervisor:** [ProxMenux Monitor](../services/proxmenux.md)
  se ejecuta en el nodo `server` y muestra sus métricas, hardware y
  topología de red. Se accede por `menu.traore.home` a través del proxy interno.
- **Disponibilidad desde Internet:** [Uptime Kuma](../services/uptime-kuma.md)
  se ejecuta en `corelab-monitor`, una VM de Compute Engine en
  `us-central1-a`. Hace comprobaciones HTTP(S), Ping o TCP según el
  monitor y avisa por Telegram cuando cambia el estado de un servicio.

### Publicación de Uptime Kuma

| Acceso | Ruta |
| --- | --- |
| Panel de administración | `https://uptime.amtraorek.es`, protegido por Cloudflare Access y el 2FA de Uptime Kuma |
| Página pública | [Estado de la infraestructura](https://uptime.amtraorek.es/status/infraestructura), disponible sin iniciar sesión |
| Origen del túnel | `http://uptime-kuma:3001`, alcanzable por `cloudflared` en la VM |
| Destinos privados de los monitores | Servicios internos de CoreLab a través del router de subred de Tailscale |

El mismo túnel de Cloudflare sirve las dos vistas. La política pública cubre
la ruta de estado y sus recursos. La aplicación del panel aplica la política
privada `acceso_privado`.

## Decisiones de diseño

- **Segmentación con VLANs y OPNsense:** al principio tenía una red plana. No pensaba crear VLANs por simplicidad, pero al montar OPNsense decidí separar los servicios, las pruebas, el acceso VPN y la gestión para controlar mejor qué tráfico pasa entre redes.
- **WireGuard (wg-easy) frente a OpenVPN:** se priorizó el control total —
  claves, peers y túnel alojados en el propio laboratorio, sin depender de
  ningún proveedor. La contrapartida es el mantenimiento propio del servicio,
  que wg-easy simplifica con su panel web y su API.
- **Nginx Proxy Manager + BIND9:** NPM gestiona la CA propia y el certificado
  wildcard, y BIND9 resuelve los nombres internos; juntos centralizan la
  entrada HTTPS de las aplicaciones internas.
- **Monitor externo:** al ejecutar Uptime Kuma en Google Cloud, el monitor y
  Telegram quedan fuera del dominio de fallo del servidor y la conexión
  doméstica. Tailscale mantiene privadas las comprobaciones y Cloudflare
  publica únicamente las vistas previstas del monitor.

## Problemas encontrados

- **Repositorio Enterprise activo sin suscripción:** Proxmox viene configurado por defecto con el repositorio `pve-enterprise`, que requiere una suscripción de pago. Al no tener suscripción, `apt-get update` fallaba y el dashboard mostraba el aviso "No hay una suscripción válida".  <br>
  ![Aviso de suscripción no válida](../../screenshots/network/suscripcion-no-valida-proxmox.png)

   Dentro de **Sistema → Repositorios**, se confirmó que el repositorio `pve-enterprise` estaba activado (`Enabled: true`) apuntando a `enterprise.proxmox.com/debian/pve`, y no había ningún repositorio `pve-no-subscription` configurado.

  ![Repositorio Enterprise activado sin suscripción](../../screenshots/network/suscripcion-no-valida-proxmox-desactivar.png)

  **Solución:** desactivé `pve-enterprise` y añadí `pve-no-subscription`. Volví a actualizar los paquetes y ya no dio errores. El aviso amarillo indica que ese repositorio no se recomienda para producción.  <br>
  ![Repositorio no-subscription activado correctamente](../../screenshots/network/solucion-suscripcion-no-valida-proxmox.png)
- ### Consola de Proxmox no carga a través del dominio interno

Al acceder a Proxmox mediante `server.traore.home` (a través de Nginx Proxy Manager), la consola noVNC de los nodos/LXC no cargaba, mostrando el siguiente error:
```
failed waiting for client: timed out
TASK ERROR: command '/usr/bin/termproxy 5900 --path /nodes/server --perm Sys.Console --vncticket-endpoint --verify-port --ticket-fd 6 -- /bin/login -f root' failed: exit code 1
```
![Error de Proxmox](../../screenshots/network/proxmox-error.png)
Accediendo directamente por IP (`192.168.1.90:8006`) la consola sí funcionaba, lo cual significaba un problema del proxy y no del hipervisor (Proxmox).

**Causa:** la consola de Proxmox usa una conexión WebSocket independiente de la conexión HTTPS normal para transmitir vídeo/teclado en tiempo real. Dentro de nuestro proxy no teníamos habilitado el soporte de WebSockets en ese host proxy, por lo que la conexión nunca llegaba a establecerse y no nos podiamos conectar correctamente de manera remota.

**Solución:** en Nginx Proxy Manager, dentro de la configuración del host `server.traore.home`, activar la opción **"Websockets Support"**. Tras esto, la consola volvió a funcionar con normalidad accediendo por el dominio interno.  <br>
![Solución al error de Proxmox](../../screenshots/network/proxmox-solution.png)

---

*Última actualización: 25/12/2026*
