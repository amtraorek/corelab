# AdGuard Home

## Descripción


Servidor DNS que bloquea publicidad, rastreadores y dominios maliciosos a nivel de red. Todos los dispositivos de la red pasan por aquí para resolver dominios, así que el filtrado se aplica sin tener que tocar nada en cada dispositivo por separado.

## Objetivo

Valoré Pi-hole primero, que es la opción más conocida y la que más se recomienda. Finalmente elegí AdGuard Home por dos motivos: la interfaz es más moderna, y trae soporte nativo para DNS-over-HTTPS/DoT sin depender de plugins adicionales. Tampoco necesita `dnsmasq` como Pi-hole, lo que hizo más sencilla la integración con mi DNS interno (BIND9)


## Integración en la infraestructura

Los VMID y las direcciones de referencia se recogen en el
[inventario de CoreLab](../architecture/network.md#esquema-de-ips).

AdGuard Home se ejecuta en un contenedor Debian 12 y actúa como DNS primario de
la red. La captura del router corresponde a la configuración inicial.
 ![Configuración de DNS](../../screenshots/network/router-configuration.png)

 Las consultas de `*.traore.home` se reenvían a BIND9 para resolver los dominios internos; el resto se resuelve contra DNS público.
 ![Configuración de DNS](../../screenshots/adguard/adguard-bind-configuration.png)
  Se accede vía `adguard.traore.home`, a través de Nginx Proxy Manager con HTTPS.


```text
Cliente
       │
       ▼
AdGuard Home (bloqueo + filtrado)
       │
       ├── *.traore.home → BIND9 (DNS interno)
       └── resto de dominios → Quad9 (Internet)
```

## Resultados de la captura

- **Consultas DNS gestionadas:** en torno a 24.000 consultas/24h en la red doméstica
- **Bloqueo por filtros:** ~23% de las consultas totales bloqueadas (publicidad y rastreadores)
- **Tiempo medio de procesamiento:** 12 ms
- **Dominios más bloqueados:** dominios de telemetría y tracking (analíticas y registros de apps de streaming)
- **Clientes monitorizados:** cada dispositivo de la red aparece identificado por IP, con estadísticas individuales de las peticiones

## Ejemplos
### Panel de control de AdGuard Home
![Panel de control de AdGuard Home](../../screenshots/adguard/dashboard.png)
*Panel principal con estadísticas de consultas DNS, filtros aplicados y clientes más frecuentes.*
### Panel de bloqueo de servicios
![Panel de bloqueo de servicios](../../screenshots/adguard/bloqueo-de-servicios.png)
*Ejemplo de dominios i servicios web bloqueados a partir de filtraje — Gemini, Grok, Manus.*
### Panel de registros de consultas
![Registro de consultas de AdGuard Home](../../screenshots/adguard/registro-de-consultas.png)
*Registro de consultas DNS con respuestas externas e internas.*
