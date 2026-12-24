# Uptime Kuma - Monitorización externa

## Descripción

Uptime Kuma comprueba la disponibilidad de los servicios de CoreLab y envía
avisos de caída y recuperación por Telegram. Se ejecuta en `corelab-monitor`, una
VM de Google Cloud Compute Engine dedicada a la monitorización.

## Objetivo

Decidí mover Uptime Kuma a Google Cloud porque, si el servidor de casa se apaga o pierde Internet, una instalación local tampoco podría avisarme. La
[página pública de estado](https://uptime.amtraorek.es/status/infraestructura)
permite consultar la disponibilidad de la infraestructura.

## Integración en la infraestructura

- **Red privada:** la VM se conecta a [Tailscale](tailscale.md) y acepta las rutas
  anunciadas por el router de subred de CoreLab. Así puede comprobar los
  servicios internos desde Google Cloud.
- **Publicación:** el túnel `corelab-monitor` sirve el panel y la página de
  estado en `uptime.amtraorek.es`. Cloudflare Access protege el panel con la
  política `acceso_privado`.
- **Notificaciones:** el bot **Infraestructura - CoreLab & Secops Lab** recibe
  los cambios de estado por Telegram.

```mermaid
flowchart TD
    ADMIN["Administrador"] --> ACCESS["Cloudflare Access"]
    ACCESS --> TUN["Cloudflare Tunnel"]
    PUBLICO["Visitante de la página de estado"] --> TUN
    TUN --> VM["corelab-monitor · Google Cloud"]
    VM -->|comprobaciones| TS["Tailscale"]
    TS --> CORE["Servicios de CoreLab"]
    VM -->|alertas| TG["Telegram"]
```

## Recursos asignados

| Recurso | Valor |
| --- | --- |
| **Instancia** | `corelab-monitor` en Google Cloud Compute Engine |
| **Zona** | `us-central1-a` |
| **Tipo de máquina** | `e2-small`, 2 GB de RAM |
| **Sistema operativo** | Debian GNU/Linux 13 (Trixie) |
| **Disco de arranque** | Disco persistente balanceado de 30 GB |

## Configuración

- **Creación de la VM:** en **Compute Engine → Instancias de VM → Crear
  instancia** se eligieron el nombre, la zona, el tipo de máquina y el disco
  con Debian 13. El primer acceso se hizo con SSH en el navegador. Después se
  configuró el acceso con clave desde la terminal local y se instaló Docker
  Engine con el complemento Compose.
- **Contenedores:** el proyecto Compose está en `/opt/uptime-kuma`. Incluye
  `uptime-kuma`, con un volumen persistente para `/app/data`, y `cloudflared`,
  que lee el token del túnel desde un archivo `.env` local. El origen
  configurado en Cloudflare es `http://uptime-kuma:3001`.
- **Autenticación del panel:** tras pasar por Cloudflare Access, Uptime Kuma
  requiere su propio inicio de sesión con verificación en dos pasos (2FA).
- **Monitores:** las comprobaciones HTTP(S) verifican servicios como Nextcloud,
  Grafana, Immich y Ntfy. Las pruebas Ping y TCP ayudan a diagnosticar la
  conectividad. El intervalo de los monitores de ejemplo es de 60 segundos.
- **Página de estado:** la aplicación `uptime-público` de Cloudflare Access
  permite consultar `/status/infraestructura` sin iniciar sesión. Incluye las
  rutas `/status`, `/assets`, `/api/status-page`, `/upload` y `/icon.svg`.
  La página muestra CoreLab, Red y Gestión, SecopsLab y VPN.
- **Telegram:** se configuró el bot en Uptime Kuma con un identificador de chat
  y una plantilla de mensaje. Se probó el envío y se observaron avisos de
  caída y recuperación.
- **Avisos de infraestructura:** en Compute Engine se preparó un canal de
  correo y se seleccionó una plantilla para avisar si la CPU supera el 80 %
  durante cinco minutos. Para la salud del túnel se preparó un aviso en
  Cloudflare y el Worker `atk-telegram-alerts`. Queda pendiente comprobar
  la entrega de ese aviso a Telegram.

## Problemas encontrados

- **Arranque del conector:** en el primer arranque Compose avisó de que
  `TUNNEL_TOKEN` no estaba definido. Se corrigió el archivo `.env`, se
  recrearon los contenedores y se comprobó que el conector estaba activo.
- **Caída simultánea de monitores:** si la VM pierde la conexión con CoreLab,
  varios servicios pueden aparecer como caídos a la vez. Comprobar el monitor
  de VPN y probar la conectividad directa ayuda a localizar el fallo.

## Ejemplos

![Nombre y zona de la instancia](../../screenshots/uptime-kuma/gcp-nombre-zona.png)
*Configuración de `corelab-monitor` en la zona `us-central1-a`.*

![Configuración de la VM en Compute Engine](../../screenshots/uptime-kuma/vm-google-cloud.png)
*Selección de la máquina e2-small y de la zona de despliegue.*

![Disco de arranque de la VM](../../screenshots/uptime-kuma/gcp-disco-arranque.png)
*Imagen Debian 13 y disco persistente balanceado de 30 GB.*

![Instancia en ejecución en Compute Engine](../../screenshots/uptime-kuma/gcp-instancia-activa.png)
*VM creada y disponible para iniciar una sesión SSH.*

![Primera sesión SSH desde el navegador de Compute Engine](../../screenshots/uptime-kuma/gcp-ssh-navegador.png)
*Primera conexión a Debian con la opción SSH en el navegador de Compute Engine.*

![Prueba de conectividad privada](../../screenshots/uptime-kuma/conexion-tailscale-redactada.png)
*Ping desde la VM a la red privada de CoreLab, con dos respuestas y 0 % de pérdida.*

![Ruta del túnel hacia Uptime Kuma](../../screenshots/uptime-kuma/cloudflare-origen-kuma.png)
*El hostname del panel apunta al servicio de Compose por el puerto 3001.*

![Conector activo en Cloudflare Tunnel](../../screenshots/uptime-kuma/cloudflare-conector-activo.png)
*Cloudflare muestra el conector en buen estado después de corregir el arranque.*

![Aplicaciones de Cloudflare Access](../../screenshots/uptime-kuma/cloudflare-access-apps.png)
*Políticas de acceso del panel y de la página pública.*

![Confirmación de que el 2FA está habilitado en Uptime Kuma](../../screenshots/uptime-kuma/kuma-2fa-activo.png)
*Confirmación de Uptime Kuma al habilitar la verificación en dos pasos.*

![Monitor HTTPS de Nextcloud](../../screenshots/uptime-kuma/kuma-monitor-nextcloud.png)
*Comprobación de Nextcloud con un intervalo de 60 segundos.*

![Panel de monitores de Uptime Kuma](../../screenshots/uptime-kuma/monitores-cloud.png)
*Estado y tiempos de respuesta de los servicios.*

![Rutas públicas en Cloudflare Access](../../screenshots/uptime-kuma/cloudflare-destinos-publicos.png)
*Rutas de la aplicación pública para la página de estado y sus recursos.*

![Página pública de estado](../../screenshots/uptime-kuma/estado-publico.png)
*Vista pública con los cuatro grupos de servicios.*

![Configuración de Telegram en Uptime Kuma](../../screenshots/uptime-kuma/telegram-configuracion-kuma.png)
*Notificación de Telegram en Uptime Kuma con las credenciales ocultas.*

![Notificaciones de caída en Telegram](../../screenshots/uptime-kuma/telegram-alertas-caida.png)
*Speedtest y Homarr superaron el tiempo de espera del monitor.*

![Notificaciones de recuperación en Telegram](../../screenshots/uptime-kuma/telegram-alertas-recuperacion.png)
*Avisos de recuperación de servicios y grupos en el chat del bot.*

![Plantilla de alerta de CPU en Google Cloud](../../screenshots/uptime-kuma/gcp-politica-alerta-cpu.png)
*Selección de la alerta de CPU alta para la VM de monitorización.*
