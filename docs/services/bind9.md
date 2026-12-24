# BIND9

## Descripción

BIND9 es un servidor DNS que utilizo para resolver el dominio interno de mi
homelab (`traore.home`), asignando nombres a cada uno de mis servicios en
lugar de tener que recordar las direcciones IP y sus puertos.

## Objetivo

Ya había trabajado con BIND9 y quería practicar con una zona DNS propia en lugar de limitarme a las reglas de reescritura de AdGuard Home.

## Integración en la infraestructura

Los VMID y las direcciones de referencia se recogen en el
[inventario de CoreLab](../architecture/network.md#esquema-de-ips).

- Desplegado en un contenedor Debian 12.
- Gestiona la zona interna `traore.home`
- AdGuard Home reenvía a BIND9 cualquier consulta que termine en `.traore.home`
![Configuración de DNS](../../screenshots/adguard/adguard-bind-configuration.png)
- El resto de tráfico DNS lo resuelve AdGuard directamente contra el DNS público
- Cada servicio de la infraestructura tiene su propio registro dentro de esta zona (ej. `adguard.traore.home`, `vault.traore.home`, `monitor.traore.home`...)
![Configuración de DNS](../../screenshots/bind9/bind9-configuration.png)

```text
AdGuard Home
     │
     ├── *.traore.home ──► BIND9 (resuelve la zona interna)
     └── resto de dominios → DNS público (Internet)
```

## Configuración

- **Zona gestionada:** `traore.home`
- **Registros:** los nombres servidos por Nginx Proxy Manager apuntan a la
  entrada del proxy. El proxy envía cada solicitud al servicio correspondiente.
- **Relación con el resto del stack:** Es el paso intermedio entre AdGuard Home (que decide qué reenviar) y la resolución final de cada nombre interno.

## Cómo lo verifiqué

![Consulta DNS de un servicio interno](../../screenshots/bind9/nslookup.png)
*Prueba histórica con `nslookup`: el nombre interno devuelve la dirección del proxy de aquella instalación.*
