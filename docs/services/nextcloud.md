# Nextcloud

## Descripción

Uso Nextcloud para guardar y sincronizar mis archivos en mi propio servidor como alternativa a Google Drive.

## Objetivo

Buscaba una alternativa self-hosted a Google Drive que permitiera sincronización multiplataforma, edición colaborativa de documentos y control total sobre mis datos. El objetivo final es migrar todo mi Google Drive a Nextcloud y borrar el contenido de Drive.

## Integración en la infraestructura

Los VMID y las direcciones de referencia se recogen en el
[inventario de CoreLab](../architecture/network.md#esquema-de-ips).

- Desplegado en un LXC (hostname `nextcloud`), en modo **privilegiado** con nesting/keyctl activados, necesario para que funcionara el mount CIFS del share NAS junto con Docker.

 ![Privilegios](../../screenshots/nextcloud/privilegios.png)

- Corre vía Docker Compose con tres contenedores: `nextcloud-app`, `nextcloud-redis` (redis:alpine) y `nextcloud-db` (mariadb:10.11), expuesto en el puerto 8080

 ![Privilegios](../../screenshots/nextcloud/docker-containers.png)

- Almacenamiento en el pool ZFS `storage` de [OpenMediaVault](openmediavault.md) (`nas.traore.home`), a través del share compartido `nextcloud`
- Nextcloud Office vía un contenedor Collabora Online independiente (`collabora`, imagen `collabora/code`) en la red Docker `root_nextcloud-net`, publicado en el puerto `9980` del LXC y expuesto por NPM como `office.traore.home`

```text
Dispositivos (web/desktop/móvil)
     │
     └── drive.traore.home ──► Nextcloud (app + Redis + MariaDB)
                                        │
                                        ├── share SMB `nextcloud` ──► pool ZFS `storage` (OpenMediaVault)
                                        └── office.traore.home ──► collabora (Docker, root_nextcloud-net)
```

## Configuración

- **LXC:** privilegiado, nesting/keyctl activados
- **Contenedores:** nextcloud-app, nextcloud-redis (redis:alpine), nextcloud-db (mariadb:10.11), puerto 8080
- **Office:** Collabora Online, puerto 9980, expuesto vía NPM con verificación de certificado backend desactivada

![Integración de Collabora](../../screenshots/nextcloud/collabora-integracion.png)
- **Almacenamiento:** share SMB `nextcloud` sobre pool ZFS `storage`

## Incidencias y soluciones

- **CODE embebido (richdocumentscode) descartado:** fallaba por problemas de socket dentro de Docker. Se optó por un contenedor Collabora Online separado, que sí funcionó.
- **Mount CIFS no persistente:** el share SMB del NAS no estaba en `/etc/fstab`, así que no sobrevivía a reinicios de la LXC. Esto causaba el error "carpeta de datos inválida" al perderse el mount. Véase la [incidencia compartida con Immich](immich.md#incidencias-encontradas).

## Cómo lo verifiqué

El 13/12/2026 comprobé Nextcloud y pude editar un DOCX con Collabora, como se ve en la captura. Me falta probar que, después de reiniciar el LXC, el recurso CIFS sigue montado y puedo abrir y guardar archivos.

## Ejemplos
![Documentos](../../screenshots/nextcloud/ejemplo-edicion.png)
*Ejemplo de edición de documentos (docx) tras la implementación de Collabora*
![Carpetas](../../screenshots/nextcloud/ejemplo-carpeta.png)
*Ejemplo de carpetas y subcarpetas creadas*
