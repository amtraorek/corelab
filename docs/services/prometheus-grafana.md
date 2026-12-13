# Prometheus + Grafana

## Descripción

Prometheus es un sistema de monitorización que recolecta y almacena datos
(CPU, RAM, disco, red...) de los servidores de mi infraestructura. Grafana se
conecta a esos datos y los consigue transformar en dashboards visuales, permitiendo visualizar el estado de cada servidor con sus métricas correspondientes.

## Objetivo
Uno de los principales dilemas a la hora del monitoraje fue elegir la herramienta correcta. Lo elegí principalmente por encima de **Zabbix** porque actualmente es la
herramienta más usada para monitorización en entornos cloud y Kubernetes,
tecnologías que tienen mucha demanda a día de hoy. También cuenta con más soporte y una
comunidad más activa que está en crecimiento, lo que también facilita encontrar
documentación y resolver problemas.


## Integración en la infraestructura

Los VMID y las direcciónes de referencia se recogen en el
[inventario de CoreLab](../architecture/network.md#esquema-de-ips).

El stack se ejecuta en un contenedor Debian 12:

- **Node Exporter** corre en la propia LXC y expone las métricas del sistema
  (CPU, RAM, disco, red) en el puerto 9100.
- **Prometheus** recoge esas métricas cada 15 segundos  y las
  almacena en su base de datos interna, disponible en el puerto 9090.
- **Grafana** se conecta a Prometheus (puerto 9090) como fuente de datos y los convierte en
  dashboards, disponibles en el puerto 3000.

El servicio está publicado a través de Nginx Proxy Manager con HTTPS, accesible
en la dirección `monitor.traore.home`, usando el mismo certificado  interno que el
resto de servicios del homelab.

La configuración descrita incluye la propia LXC del stack y el nodo
Proxmox `server`. La lista vigente de destinos se verifica en Prometheus.

## Configuración

- **Dashboard importado:** [Node Exporter Full (ID 1860)](https://grafana.com/grafana/dashboards/1860),
  el dashboard de referencia de la comunidad para visualizar métricas de
  Node Exporter — incluye CPU, memoria, disco, red y presión del sistema
- **Acceso:** `monitor.traore.home` (HTTPS vía Nginx Proxy Manager)



## Cómo lo verifiqué

La captura muestra que Grafana recibió métricas del nodo y de sus invitados
en el momento de la prueba. Para registrar la cobertura actual, revisar
**Status → Targets** en Prometheus y anotar el nombre de cada destino, el
exportador y si aparece como `UP`.

## Ejemplos

![Panel Proxmox via Prometheus en Grafana](../../screenshots/prometheus-grafana/dashboard.png)
*Captura histórica de «Proxmox via Prometheus» con métricas de los invitados y los VMID anteriores.*
