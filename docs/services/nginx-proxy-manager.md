# Nginx Proxy Manager

## Descripción

Nginx Proxy Manager (NPM) es un proxy inverso con interfaz web que gestiona
el acceso a todos los servicios de mi homelab a través de un único punto
de entrada, aplicando HTTPS (TLS) a cada uno de ellos para que tengan seguridad.

## Objetivo

Lo elegí por encima de configurar Nginx manualmente, porque ofrece una interfaz web
sencilla para gestionar certificados y hosts proxy, sin tener que editar
ficheros de configuración manualmente cada vez que añado un servicio nuevo o un acceso web.

## Integración en la infraestructura

Los VMID y las direcciones de referencia se recogen en el
[inventario de CoreLab](../architecture/network.md#esquema-de-ips).

- Desplegado en un contenedor Debian 12.
- Es el punto de entrada para acceder a todos los servicios mediante
  subdominios del dominio interno (`.traore.home`)
- Cada servicio tiene un "Proxy Host" configurado en NPM, con "Force SSL"
  activado para redirigir las peticiones HTTP a HTTPS.
- Usa un certificado wildcard emitido por la CA interna,
  válido para `*.traore.home`
- BIND9 resuelve cada subdominio a la IP de NPM, que redirige internamente al
  puerto correspondiente de cada LXC

```text
Cliente
       │
       ▼
BIND9 resuelve *.traore.home → IP de Nginx Proxy Manager
       │
       ▼
Nginx Proxy Manager (HTTPS)
       │
       ├── server.traore.home   → Nodo Principal (Proxmox)
       ├── adguard.traore.home   → AdGuard Home
       ├── vault.traore.home     → Vaultwarden
       ├── monitor.traore.home   → Grafana
       └── ...
```

## Configuración

- **Certificado:** wildcard (`*.traore.home`) emitido por la CA interna
- **Force SSL:** activado en todos los proxy hosts.
- **Un proxy host por servicio**, cada uno apuntando a la IP interna y puerto de su LXC correspondiente.

## Ejemplos

![Listado de proxy hosts](../../screenshots/nginx-proxy-manager/hosts.png)
*Listado de servicios publicados a través de Nginx Proxy Manager*
