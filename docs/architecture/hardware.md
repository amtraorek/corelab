# Hardware — CoreLab

## Equipo

| Componente | Detalle |
|---|---|
| **Equipo** | HP ProDesk 600 G4 Mini |
| **CPU** | Intel Core i7-8700T (6 núcleos / 12 hilos) |
| **RAM** | 32 GB DDR4 de 3200 MHz (2 × 16 GB, doble canal) |
| **Almacenamiento Principal** | 512 GB NVMe Micron PCIe 3x4 |
| **Almacenamiento secundario** | 500 GB SSD Goldenfir + 480 GB SSD Netac |
| **Hipervisor** | Proxmox VE 9.3.1 |

## Por qué elegí este hardware

Elegí un **HP ProDesk 600 G4 Mini** por su tamaño, su consumo contenido y porque
ya había trabajado con este modelo durante mis prácticas.

Opté por un **i7-8700T** para aprovechar 6 núcleos y 12 hilos, más potencia que otros modelos equivalentes de mini PC de la misma gama.

Reutilicé un NVMe como disco principal del sistema. Los dos SSD secundarios se
dedican al almacenamiento de datos y a las copias de seguridad.

Elegí 32GB de RAM pensando en los distintos servicios que tengo previsto ir añadiendo a futuro, dejando margen de crecimiento.


## Imágenes

![HP ProDesk 600 G4 Mini — exterior](../../screenshots/hardware/prodesk-exterior.png)
*HP ProDesk 600 G4 Mini, vista exterior*

![Hardware físico — HP ProDesk 600 G4 Mini](../../screenshots/hardware/interior-prodesk.png)
*Interior del HP ProDesk 600 G4 Mini*

![Resumen de recursos en Proxmox](../../screenshots/hardware/proxmox-overview.png)
*Uso de CPU, memoria y disco del nodo `server` en Proxmox VE 9.3.1.*

## Dificultades y problemas

La principal dificultad a la hora de decidir el hardware fue encontrar un modelo con una CPU de 6 núcleos, necesaria para poder correr varios servicios simultáneamente sin quedarme corto de potencia.

La otra gran dificultad fue conseguir 32GB de RAM. Debido a la fuerte demanda de memoria RAM por parte de los centros de datos (CPD) para IA, el precio subió bastante, lo que me obligó a pasar varias semanas buscando en el mercado de segunda mano hasta encontrar un módulo a buen precio.

---

*Última actualización: 15/12/2026*
