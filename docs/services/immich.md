# Immich

## Descripción

Immich es una plataforma self-hosted de gestión y backup de fotos y vídeos, pensada como alternativa a Google Photos. La utilizo para centralizar las fotos de casa y dejar de depender de servicios de terceros.

## Objetivo

Quería dejar de depender de Google Photos y poder subir las fotos del móvil automáticamente al NAS de casa.
## Integración en la infraestructura

Los VMID y las direcciones de referencia se recogen en el
[inventario de CoreLab](../architecture/network.md#esquema-de-ips).

- Desplegado con Docker en un contenedor LXC.
- Almacenamiento en el pool ZFS `storage` de [OpenMediaVault](openmediavault.md) (`nas.traore.home`), a través del share compartido `immich`
- Acceso desde red interna y remoto vía WireGuard
- El 25/12/2026, Immich mostraba 41.340 fotos, 15.474 vídeos y 225 GiB de archivos.

```text
Dispositivos (móvil/web)
     │
     └── fotos.traore.home ──► Immich (LXC)
                                     │
                                     └── share SMB `immich` ──► pool ZFS `storage` (OpenMediaVault)
```

## Configuración
- **Despliegue:** Docker dentro del LXC.

 ![Contenedores desplegados con docker](../../screenshots/immich/docker-containers.png)
- **Recursos actuales (LXC 108):** 8 vCPU, 16 GiB de RAM, 4 GiB de swap y 30 GiB de disco raíz.
- **Versión de Immich:** v4.0.1 (25/12/2026).
- **Almacenamiento:** share SMB `immich` sobre pool ZFS `storage`
- **Acceso:** red interna + WireGuard

## Incidencias encontradas

### Mount CIFS no persistente causa 502 en Immich y Nextcloud

El almacenamiento de Immich y Nextcloud vive en shares SMB del NAS ([OpenMediaVault](openmediavault.md)), montados en cada LXC con `mount -t cifs` de forma manual, sin haberlo puesto en `/etc/fstab`. Al reiniciar el servidor o el contenedor LXC, el mount se pierde y Docker monta el punto como una carpeta local vacía en vez de la real. El servicio detecta que faltan sus archivos de verificación de integridad y entra en bucle de reinicio (`Restarting (1)`), provocando `502 Bad Gateway` en el proxy.

 ![Fotos sin cargar en Immich tras el fallo de mount](../../screenshots/immich/error_502.png)

**Solución:** remontar el share manualmente y recrear los archivos marcador que falten (`.immich` en cada subcarpeta de Immich), luego reiniciar el contenedor. La validación de la persistencia se recoge en el apartado siguiente.

 ![Configuración del montaje CIFS](../../screenshots/immich/solucion.png)



### Espacio insuficiente al actualizar a v4.0.1 (25/12/2026)

Al actualizar Immich con Docker Compose, apareció `no space left on device` al extraer una de las imágenes. Con `df -h /` vi que el disco raíz de 20 GiB del LXC estaba al 100 %. Amplié el disco a 30 GiB desde Proxmox y volví a ejecutar el despliegue. La captura de estadísticas confirma que Immich v4.0.1 volvió a estar en línea.

## Cómo lo verifiqué

El 13/12/2026 comprobé que podía acceder a Immich y a la biblioteca de fotos. Me falta reiniciar el LXC y comprobar que el recurso SMB se monta automáticamente, que Docker arranca y que puedo abrir una foto existente. Véase también la
[incidencia de Nextcloud](nextcloud.md#incidencias-y-soluciones).

## Ejemplos
![Panel principal de fotos](../../screenshots/immich/fotos.png)
*Panel principal mostrando los archivos multimedia por fechas*

![Estadísticas actuales del servidor](../../screenshots/immich/estadísticas-del-server.png)
*Estadísticas del 25/12/2026: 41.340 fotos, 15.474 vídeos y 225 GiB (v4.0.1).*

![Ejemplo de administracion de usuarios](../../screenshots/immich/users.png)
*Ejemplo de administración de usuarios*
