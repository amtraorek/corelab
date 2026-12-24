# Proxmox Backup Server

## Descripción

Proxmox Backup Server (PBS) es la solución oficial de Proxmox para backups incrementales y deduplicados de VMs y contenedores LXC. Lo uso para centralizar y automatizar los backups de todo el nodo CoreLab.

## Objetivo

Necesitaba copias de seguridad fuera del disco principal para recuperar una máquina si falla. Elegí PBS porque se integra con Proxmox VE y permite ahorrar espacio con backups incrementales y deduplicación. Los dos discos siguen en el mismo equipo físico, por lo que también me falta una copia externa.

## Integración en la infraestructura

Los VMID y las direcciones de referencia se recogen en el
[inventario de CoreLab](../architecture/network.md#esquema-de-ips).

- Desplegado en una VM independiente en el nodo Proxmox de CoreLab.
- El datastore `pbs-corelab` se monta por NFS desde el pool ZFS `backup`
  de [OpenMediaVault](openmediavault.md). El nombre del pool se ve en la
  captura de OMV.
- Registrado como storage tipo "Proxmox Backup Server" en el Datacenter del nodo Proxmox VE, lo que permite lanzar backup jobs directamente desde la interfaz de Proxmox sobre las LXC y VMs del CoreLab

## Recursos asignados

| Recurso | Valor |
|---------|------:|
| **vCPU** | 2 |
| **RAM** | 4 GB |
| **Disco SO** | 32 GB |
| **Datastore** | NFS |

```text
Proxmox VE (server) ──backup job──► Proxmox Backup Server
                                              │
                                              └── mount NFS ──► OpenMediaVault
                                                                      │
                                                                      └── pool ZFS `backup`
```

## Configuración

- **Datastore:** `pbs-corelab`.
- **Backing path:** `/mnt/backups` (mount NFS persistente vía `/etc/fstab`)
- **Export NFS:** ruta `/export/proxmox-server_backups` en OpenMediaVault.
  La captura de `fstab` documenta el montaje inicial.

![Configuracion del fstab de montaje de la carpeta](../../screenshots/proxmox-backup-server/fstab_configuracion.png)

- **Repositorio APT:** cambiado de `enterprise` (requiere suscripción) a `pbs-no-subscription`, ya que no tengo la licencia de pago

![Carpeta backup compartida](../../screenshots/proxmox-backup-server/carpetas_compartidas_backup.png)

- **Storage registrado en Proxmox VE:** `Datacenter → Almacenamiento → Agregar → Proxmox Backup Server`, apuntando a `192.168.1.109`, datastore `pbs-corelab`, autenticado con `root@pam` y verificado con el fingerprint SHA-256 del certificado (obtenido con `proxmox-backup-manager cert info`)

- **Trabajo de copia documentado:** diario a las 03:00, modo Snapshot,
  compresión ZSTD y retención `keep-last=2`. La selección actual de VMs y
  LXC se comprueba en el trabajo de copia de Proxmox VE.

## Incidencias encontradas

- **El servicio NFS de OMV aparecía "habilitado" en la interfaz pero `/etc/exports` estaba vacío**: el interruptor general de NFS en Servicios > NFS > Configuración estaba desactivado a nivel de sistema, aunque el share individual sí estuviera creado. Solución: activar el toggle general del servicio NFS en OMV, no solo crear el share.

![Error NFS](../../screenshots/proxmox-backup-server/error-nfs.png)

- **`EPERM: Operation not permitted` al crear el datastore en PBS**: el export de OMV tenía `root_squash` activo por defecto, impidiendo que PBS (que opera como root) creara la estructura de carpetas del datastore. Solucionado añadiendo `no_root_squash` a las opciones extra del share NFS en OMV.

![Error no root squash](../../screenshots/proxmox-backup-server/error_no_root_squash.png)

## Ejemplos

![Ejemplo de instalación de Backup Server](../../screenshots/proxmox-backup-server/instalacion.png)
*Ejemplo de instalación de Backup Server*

![Ejemplo de configuración de copia de seguridad](../../screenshots/proxmox-backup-server/configuracion-backup.png)
*Ejemplo de configuración de copia de seguridad*

![Ejemplo de copia de seguridad](../../screenshots/proxmox-backup-server/backup-ejemplo.png)
*Ejemplo de copia de seguridad, en ejecución*




## Capturas del despliegue

![Estado del nodo en la instalación documentada](../../screenshots/proxmox-backup-server/estado-actual-server.png)

![Estado del almacenamiento de copias](../../screenshots/proxmox-backup-server/estado-actual.png)
