# Homarr — Panel de Inicio Centralizado

## Descripción

Homarr es el panel de inicio autoalojado de CoreLab. Reúne enlaces a los
servicios del laboratorio y muestra información de Proxmox e Immich mediante
integraciones.

## Objetivo

Tener un único punto de entrada para abrir los servicios internos y consultar
su estado sin entrar en cada aplicación. Cada integración usa sus propias
credenciales. Homarr ocupa el lugar que se había previsto para Homepage.

## Integración en la infraestructura

- **Contenedor:** LXC 111 `core-dashboard` (`10.10.10.11`, puerto `7575`).
- **DNS:** registro `www IN A 192.168.1.100` en la zona BIND9 `traore.home`.
- **Proxy:** Nginx Proxy Manager publica
  `https://www.traore.home → http://10.10.10.11:7575` con certificado wildcard,
  HTTPS forzado y soporte de WebSocket.

## Configuración

- **Proxmox VE:** Homarr consulta `https://server.traore.home` mediante un
  token de API para mostrar el estado de las VMs y los contenedores LXC.
- **Immich:** Homarr consulta `https://fotos.traore.home` mediante una clave
  de API para mostrar estadísticas de la biblioteca.

Las integraciones se gestionan desde **Integraciones → Editar**, donde se
indican la URL del servicio y las credenciales y se prueba la conexión.

## Ejemplos

![Integración con Proxmox en Homarr](../../screenshots/homarr/proxmox-integration.png)
*Configuración de la integración con Proxmox.*

![Integración con Immich en Homarr](../../screenshots/homarr/immich-integration.png)
*Configuración de la integración con Immich.*
