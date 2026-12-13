# Immich

## Descripción

Immich es una plataforma self-hosted de gestión y backup de fotos y vídeos, pensada como alternativa a Google Photos. La utilizo para centralizar las fotos de casa y dejar de depender de servicios de terceros.

## Objetivo

Buscaba una alternativa self-hosted a Google Photos que permitiera subida automática desde móvil, dependiendo de mi hardware y poder más capacidad de almacenamiento.
## Integración en la infraestructura

Los VMID y las direcciones de referencia se recogen en el
[inventario de CoreLab](../architecture/network.md#esquema-de-ips).

- Desplegado con Docker en un contenedor LXC.
- Almacenamiento en el pool ZFS `storage` de [OpenMediaVault](openmediavault.md) (`nas.traore.home`), a través del share compartido `immich`
- Acceso desde red interna y remoto vía WireGuard
- Miembros de la casa ya conectados y usando el servicio activamente, `+150GB ya ocupados`.

```text
Dispositivos (móvil/web)
     │
     └── fotos.traore.home ──► Immich (LXC)
                                     │
                                     └── share SMB `immich` ──► pool ZFS `storage` (OpenMediaVault)
```

## Configuración
- **Despliegue:** Despliegue dentro del contenedor, en Docker.

 ![Contenedores desplegados con docker](../../screenshots/immich/docker-containers.png)
- **RAM:** 4 GiB en la captura histórica de Grafana. La ficha anterior
  mencionaba una ampliación a 16 GB durante la importación inicial. Queda
  pendiente confirmar en Proxmox la asignación actual.
- **Almacenamiento:** share SMB `immich` sobre pool ZFS `storage`
- **Acceso:** red interna + WireGuard

## Incidencias encontradas

### Mount CIFS no persistente causa 502 en Immich y Nextcloud

El almacenamiento de Immich y Nextcloud vive en shares SMB del NAS ([OpenMediaVault](openmediavault.md)), montados en cada LXC con `mount -t cifs` de forma manual, sin haberlo puesto en `/etc/fstab`. Al reiniciar el servidor o el contenedor LXC, el mount se pierde y Docker monta el punto como una carpeta local vacía en vez de la real. El servicio detecta que faltan sus archivos de verificación de integridad y entra en bucle de reinicio (`Restarting (1)`), provocando `502 Bad Gateway` en el proxy.

 ![Fotos sin cargar en Immich tras el fallo de mount](../../screenshots/immich/error_502.png)

**Solución:** remontar el share manualmente y recrear los archivos marcador que falten (`.immich` en cada subcarpeta de Immich), luego reiniciar el contenedor. La validación de la persistencia se recoge en el apartado siguiente.

 ![Configuración del montaje CIFS](../../screenshots/immich/solucion.png)



## Cómo lo verifiqué

Immich está operativo según la confirmación del 13/12/2026. Las capturas
muestran la biblioteca y las estadísticas. Queda pendiente registrar el
resultado de la comprobación del montaje CIFS después de
reiniciar el contenedor. En esa prueba hay que verificar que el montaje
apunta al recurso SMB, que Docker arranca con ese almacenamiento disponible
y que una foto existente se puede abrir. Véase también la
[incidencia de Nextcloud](nextcloud.md#incidencias-y-soluciones).

## Ejemplos
![Panel principal de fotos](../../screenshots/immich/fotos.png)
*Panel principal mostrando los archivos multimedia por fechas*

![Estadísticas actuales del servidor](../../screenshots/immich/estadísticas-del-server.png)
*Estadísticas actuales del servidor*

![Ejemplo de administracion de usuarios](../../screenshots/immich/users.png)
*Ejemplo de administración de usuarios*
