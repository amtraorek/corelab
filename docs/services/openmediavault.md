# OpenMediavault

## Descripción

OpenMediavault (OMV) es un sistema de gestión de almacenamiento en red (NAS) basado en Debian. Lo utilizo como el almacenamiento central de todo el homelab, sirviendo shares SMB/CIFS a los distintos servicios (Immich, Nextcloud, etc.) y como backend NFS para los backups de Proxmox Backup Server.

## Objetivo

OpenMediaVault proporciona el almacenamiento centralizado del laboratorio. Centraliza los volúmenes utilizados por los distintos servicios y separa el almacenamiento de los contenedores LXC, facilitando la administración, las copias de seguridad y la futura ampliación del sistema.

## Integración en la infraestructura

Los VMID y las direcciones de referencia se recogen en el
[inventario de CoreLab](../architecture/network.md#esquema-de-ips).

- Desplegado en una VM de Proxmox con el nombre `nas.traore.home`.
- Gestiona dos pools ZFS en passthrough:
  - `storage`: de donde salen los shares SMB/CIFS consumidos por otros servicios (Immich, Nextcloud)
  - `backup`: dedicado en exclusiva a servir como destino de backups vía NFS

![Pools backup y storage en OpenMediaVault](../../screenshots/openmediavault/pools.png)
- Los servicios de aplicación (Immich, Nextcloud) acceden vía mount CIFS/SMB desde los contenedores de Immich y Nextcloud.
- Proxmox Backup Server accede al pool `backup` vía export NFS
- Expuesto en NPM como `nas.traore.home`

## Recursos asignados

| Recurso | Valor |
|---------|------:|
| **vCPU** | 2 |
| **RAM** | 4 GB |
| **Disco SO** | 32 GB |
| **Almacenamiento** | Passthrough de 2 SSD |
| **Hostname** | nas.traore.home |

```text
Servicios (Immich, Nextcloud, ...)
     │
     └── mount CIFS ──► OpenMediaVault (nas.traore.home)
                              │
                              ├── pool ZFS `storage`
                              └── pool ZFS `backup`
                                        │
                                        └── export NFS ──► Proxmox Backup Server
```


## Configuración

| Parámetro | Valor |
|-----------|-------|
| Sistema | OpenMediaVault |
| Pools | storage, backup |
| Filesystem | ZFS |
| Compartición | SMB/CIFS |
| Backups | NFS |
| Proxy | Nginx Proxy Manager |

## Ejemplos
![Carpetas compartidas](../../screenshots/openmediavault/carpetas-compartidas.png)
*Vista de las carpetas compartidas.*

![Configuración de una pool](../../screenshots/openmediavault/configuracion-pool.png)
*Ejemplo de la creación de la pool storage*

![Configuración de los discos](../../screenshots/openmediavault/discos.png)
*Resumen de los discos configurados*
