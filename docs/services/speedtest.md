# Speedtest Tracker

## Descripción

Speedtest Tracker es una aplicación auto-hosteada que ejecuta pruebas de velocidad de internet de forma periódica y programada, guardando un histórico de resultados (descarga, subida, ping, pérdida de paquetes) con gráficos y notificaciones automáticas.

## Objetivo

Con Speedtest Tracker puedo comprobar de forma continua si mi ISP me está dando la velocidad contratada, sin tener que hacer pruebas manuales. Al guardar un histórico, permite detectar caídas de rendimiento puntuales o degradación progresiva de la conexión a lo largo del tiempo.

## Integración en la infraestructura

- Desplegado en LXC `core-speedtest` (Debian 12) mediante Docker Compose
- Base de datos SQLite (sin necesidad de motor de BBDD externo)
- Expuesto en NPM como `speedtest.traore.home`
- Notificaciones enviadas vía Apprise a un canal de Telegram dedicado

```text
Speedtest Tracker (LXC core-speedtest)
     │
     ├── Ejecuta test programado (SPEEDTEST_SCHEDULE) contra Ookla
     │
     └── Resultado ──► Apprise API (mismo LXC, puerto 8000)
                              │
                              └── tgram:// ──► Canal Telegram "CoreLab Alertas"
```

## Recursos asignados

| Recurso | Valor |
|---------|------:|
| **LXC** | core-speedtest |
| **Hostname** | speedtest.traore.home |
| **SO** | Debian 12 |
| **Proxy** | Nginx Proxy Manager |
| **Puerto (host→contenedor)** | 8765 → 80 |

## Configuración

| Parámetro | Valor |
|-----------|-------|
| Base de datos | SQLite |
| Programación de tests | Variable `SPEEDTEST_SCHEDULE` (cron) |
| Notificaciones | Apprise → Telegram |
| Servidor Apprise | Contenedor `caronc/apprise` en el mismo LXC, puerto 8000 |

## Notificaciones vía Apprise

Speedtest Tracker deprecó su integración nativa de Telegram (y la de otros canales como Discord, Slack, ntfy) a favor de Apprise, un servicio intermedio que centraliza el envío de notificaciones a más de 90 plataformas distintas mediante URLs estandarizadas.

- Se despliega un contenedor adicional `apprise` (imagen `caronc/apprise`) en el mismo LXC
- Speedtest Tracker envía la notificación a la URL del servidor Apprise (`http://<ip>:8000/notify`)
- Apprise reenvía el mensaje al canal de Telegram usando la URL `tgram://<bot_token>/<chat_id>`
- Triggers activos: aviso en cada test completado y en fallos de umbral

## Ejemplos

![Dashboard de Speedtest Tracker](../../screenshots/speedtest/dashboard.png)
*Histórico de pruebas de velocidad*

![Configuración de Apprise](../../screenshots/speedtest/speedtest-configuration.png)
*Configuración del servidor Apprise y canal de notificación*

![Notificación recibida en Telegram](../../screenshots/speedtest-tracker/telegram-notification.png)
*Resultado de speedtest recibido en el canal "CoreLab Alertas"*