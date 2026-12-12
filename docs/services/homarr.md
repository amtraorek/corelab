# Homarr — Panel de Control del CoreLab

## Descripción

Homarr es el panel de inicio (dashboard) del CoreLab: centraliza el acceso a todos los servicios desplegados y, mediante integraciones, muestra su estado en tiempo real sin necesidad de entrar en cada interfaz por separado. Sustituye a Homepage, descartado del roadmap por quedarse solo con Homarr como panel único.

## Objetivo

Tener un único punto de entrada visual a todo el CoreLab, con los siguientes propósitos:

1. **Acceso centralizado:** reunir en un solo tablero los enlaces a todos los servicios (`*.traore.home`), evitando tener que recordar o buscar cada URL.
2. **Visibilidad del estado real:** mediante integraciones, mostrar datos en vivo de cada servicio (estado de VMs/LXC en Proxmox, uso de almacenamiento en Immich, etc.) directamente desde el panel, sin entrar en cada aplicación.
3. **Gestión de accesos por credenciales dedicadas:** cada integración usa sus propias credenciales (token API, usuario, clave), aisladas del resto de servicios, para no depender de una cuenta compartida.

## Integración en la infraestructura

Homarr se publica en `server.traore.home` a través de Nginx Proxy Manager y añade integraciones con los servicios del CoreLab mediante API keys/tokens propios de cada uno:

- **Proxmox VE:** integración vía token de API (Nombre de usuario + ID de token + Clave API + Reino), apuntando a `https://server.traore.home`. Permite mostrar en el panel el estado de las VMs y LXC del host sin necesidad de abrir la consola de Proxmox.
- **Immich:** integración vía Clave API, apuntando a `https://fotos.traore.home`. Permite mostrar en el panel datos de la instancia de Immich (por ejemplo, estadísticas de fotos/álbumes) sin entrar en la propia app.

Cada integración se configura desde `Integraciones → Editar`, indicando nombre, URL del servicio y credenciales; una vez guardada, queda enlazada como "Aplicación vinculada" y puede probarse la conexión antes de confirmar.

## Ejemplos

![Centro de administración de dispositivos](../../screenshots/tailscale/admin-center.png)
*Centro de administración de Tailscale* 

![Configuración de resolución de nombres](../../screenshots/tailscale/dns-configuration.png)
*Configuración de DNS, apuntando hacia Adguard Home*

![Configuración de resolución de nombres](../../screenshots/tailscale/subnet-routes.png)
*Rutas de subred anunciadas, enrutamiento hacia Corelab*

