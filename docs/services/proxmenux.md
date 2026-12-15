# ProxMenux

## Descripción

Uso **ProxMenux** para administrar el nodo `server` desde un menú de
terminal y consultar su estado desde **ProxMenux Monitor**. El menú reúne
tareas de mantenimiento de Proxmox VE. El panel web muestra la carga, las
temperaturas y la actividad de las máquinas virtuales y los contenedores.

## Integración en CoreLab

| Componente | Configuración |
|---|---|
| Despliegue | Directamente en el nodo Proxmox VE `server` (`192.168.1.90`) |
| Menú interactivo | Comando `menu` en la consola del nodo |
| Servicio del Monitor | `proxmenux-monitor.service` en el host, TCP `8008` |
| Acceso web interno | `https://menu.traore.home` |
| Origen en el proxy inverso | `http://192.168.1.90:8008` |

ProxMenux comparte la IP del hipervisor y se ejecuta en el host, por lo que
carece de VMID propio. El acceso web sigue la ruta interna de CoreLab.
[Inventario del nodo y resolución DNS](../architecture/network.md#resolución-dns-interna).

## Instalación en el nodo

El 15/12/2026 abrí **Shell** en el nodo `server` desde la interfaz de
Proxmox VE y ejecuté el instalador estable del proyecto como `root`.
[Instrucciones oficiales de instalación](https://proxmenux.com/es/docs/installation/).

```bash
bash -c "$(wget -qLO - https://raw.githubusercontent.com/MacRimi/ProxMenux/main/install_proxmenux.sh)"
```

Seleccioné español durante la instalación. El instalador preparó las
dependencias, creó el lanzador y dejó activo ProxMenux Monitor. Al terminar,
usé este comando para abrir el menú principal.

```bash
menu
```

![Menú principal de ProxMenux en español](../../screenshots/proxmenux/menu-terminal.png)

### Posinstalación de Proxmox VE

Desde **Configuración post instalación de Proxmox** ejecuté el script de
posinstalación. Entre las opciones seleccionadas estaban configurar los
repositorios APT, instalar utilidades comunes y actualizar el sistema.
El resumen del script confirmó los cambios aplicados.

- Configuración del repositorio `pve-no-subscription` para Proxmox VE 9.
- Actualización de 164 paquetes. El nodo pasó de Proxmox VE **9.2.18**
  a **9.3.1** sobre Debian Trixie.
- Instalación de Fastfetch con el logotipo personalizado `atk-ascii.txt`
  y arranque automático al abrir la consola.
- Instalación de Figurine con alias añadidos a `.bashrc`.

![Resumen de la posinstalación con Proxmox VE 9.3.1, Fastfetch y Figurine](../../screenshots/proxmenux/posinstalacion.png)

## Acceso interno al Monitor

1. En [Nginx Proxy Manager](nginx-proxy-manager.md) creé un **Proxy Host**
   para `menu.traore.home` con esquema `http`, destino `192.168.1.90`,
   puerto `8008` y **Websockets Support** activado. En la pestaña **SSL**
   seleccioné el certificado interno de `traore.home`.
2. En [BIND9](bind9.md) añadí el registro `menu IN A 192.168.1.100` a
   `/etc/bind/db.traore.home`. La IP es la entrada interna al proxy.
   Validé la zona con `named-checkzone` y reinicié BIND9.
3. [AdGuard Home](adguard.md) reenvía las consultas de `traore.home` a
   BIND9. En la grabación, el nombre todavía falló en una primera prueba
   de resolución tras reiniciar BIND9. Las capturas posteriores muestran
   que el panel cargó correctamente desde el dominio interno.

![Proxy Host de menu.traore.home con destino 192.168.1.90:8008 y soporte WebSockets](../../screenshots/proxmenux/proxy-host.png)

## Verificación

Desde la consola de `server` se puede consultar el estado del servicio.
Desde un cliente con el DNS de CoreLab se puede comprobar que el dominio
devuelve `192.168.1.100`.

```bash
systemctl status proxmenux-monitor.service
nslookup menu.traore.home
```

Las capturas del despliegue muestran la bienvenida y la vista **General**
del nodo `server` con estado **OK**, gráficas de CPU y RAM, temperatura
y recuento de VM y LXC. [Guía oficial de ProxMenux Monitor](https://proxmenux.com/es/docs/monitor/).

![Bienvenida a ProxMenux Monitor en el dominio interno](../../screenshots/proxmenux/bienvenida.png)

![Vista General de ProxMenux Monitor con métricas del nodo server](../../screenshots/proxmenux/panel-general.png)

La vista **Hardware** muestra el Intel Core i7-8700T, los dos módulos de
16 GB y los sensores térmicos del nodo. La vista de red muestra el
tráfico del enlace físico `nic0`, los puentes `vmbr0` y `vmbr1` y sus
conexiones con las VM y los LXC.

![Inventario de CPU, placa base y memoria en ProxMenux Monitor](../../screenshots/proxmenux/hardware.png)

![Topología de red del nodo con nic0, vmbr0, vmbr1 y las cargas conectadas](../../screenshots/proxmenux/topologia-red.png)
