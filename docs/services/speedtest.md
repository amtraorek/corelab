# Speedtest Tracker — Monitorización de Velocidad de Red

## Descripción

Speedtest Tracker ejecuta pruebas programadas con Ookla y guarda un histórico
de descarga, subida, latencia y otras métricas del enlace de fibra de CoreLab.

## Objetivo

Comprobar la velocidad de la conexión a lo largo del tiempo y detectar caídas
puntuales o degradación del rendimiento mediante los resultados históricos.

## Integración en la infraestructura

- **Contenedor:** LXC 112 `core-speedtest` (`10.10.10.12`), con Debian 12 y
  Docker Compose. El puerto `8765` del LXC se asigna al puerto `80` del
  contenedor de Speedtest Tracker.
- **DNS:** registro `speedtest IN A 192.168.1.100` en la zona BIND9
  `traore.home`.
- **Proxy:** Nginx Proxy Manager publica
  `https://speedtest.traore.home → http://10.10.10.12:8765` con certificado
  wildcard y HTTPS forzado.

## Configuración

| Parámetro | Valor |
| --- | --- |
| Base de datos | SQLite |
| Programación de pruebas | Expresión cron en `SPEEDTEST_SCHEDULE` |
| Notificaciones | Apprise → Telegram |
| Servidor Apprise | Contenedor `caronc/apprise` en el mismo LXC, puerto `8000` |

Speedtest Tracker envía los eventos al endpoint `/notify` de Apprise. Apprise
reenvía a Telegram los resultados de las pruebas completadas y los avisos por
umbrales mediante un destino `tgram://<bot_token>/<chat_id>`.

## Problemas encontrados

- **502 Bad Gateway:** cuando el LXC está detenido, Nginx Proxy Manager no
  alcanza el servicio. Se puede arrancar desde Proxmox o con `pct start 112`.

## Ejemplos

![Dashboard de Speedtest Tracker](../../screenshots/speedtest/dashboard.png)
*Histórico de pruebas del enlace, con medidas de unos 930 Mbps de bajada.*

![Configuración de Apprise en Speedtest Tracker](../../screenshots/speedtest/speedtest-configuration.png)
*Configuración de las notificaciones de las pruebas programadas.*
