# NAS doméstico con Raspberry Pi · Plex y Tailscale

[English](README.md)

Proyecto personal de homelab realizado en 2025 con una Raspberry Pi 4 de 2 GB de RAM y Raspbian para centralizar archivos multimedia, crear bibliotecas con Plex y facilitar acceso privado a distancia mediante Tailscale.

**Estado: finalizado y desmontado.** La Raspberry Pi fue vendida; este repositorio documenta el proyecto histórico y no representa un servicio activo.

| Componente | Configuración histórica |
|---|---|
| Año | 2025 |
| Hardware | Raspberry Pi 4 |
| RAM | 2 GB |
| Sistema operativo | Raspbian (versión exacta no conservada) |
| Servidor multimedia | Plex Media Server |
| Red privada | Tailscale |

El proyecto muestra el despliegue de servicios en un equipo de recursos limitados. No se conservan el esquema de discos, las versiones de paquetes, las métricas de rendimiento ni la configuración de acceso remoto exacta. La guía es una reconstrucción de referencia, no una copia verificada de la configuración original.

## Arquitectura

```mermaid
flowchart LR
    A["Cliente local"] -->|"LAN doméstica"| B["Raspberry Pi 4 · Plex :32400"]
    C["Portátil / móvil remoto"] -->|"Red privada Tailscale"| B
    B --> D[("Discos multimedia")]
    B --> E[("Configuración y metadatos Plex")]
```

Plex gestiona bibliotecas y reproducción; Tailscale conecta dispositivos autorizados por una red cifrada. El acceso a la red no sustituye la autenticación de Plex.

## Despliegue de referencia (Raspbian / ARM)

1. Instala una versión de Raspberry Pi OS/Raspbian adecuada para el equipo, actualiza el sistema y monta el almacenamiento de forma persistente. Organiza los archivos mediante rutas como `/srv/media/movies`, `/srv/media/tv` y `/srv/media/music`. Concede lectura al servicio Plex sin permisos globales de escritura.
2. Descarga [Plex Media Server](https://www.plex.tv/media-server-downloads/) e instala el paquete compatible con la versión del sistema y la arquitectura ARM (no x86). No se conservó si el sistema original era de 32 o 64 bits. En sistemas de la familia Debian el servicio suele llamarse `plexmediaserver`. Comprueba su estado:

   ```bash
   systemctl status plexmediaserver
   ```

   Accede desde el propio servidor a `http://127.0.0.1:32400/web`, inicia sesión en Plex, configura las bibliotecas y prueba contenido propio o autorizado.

3. Instala Tailscale con la [guía de Linux](https://tailscale.com/kb/1031/install-linux). En el NAS:

   ```bash
   sudo tailscale up
   tailscale status
   tailscale ip -4
   ```

   Añade NAS y cliente a la misma tailnet y limita los permisos para que solo usuarios/dispositivos previstos accedan al puerto TCP 32400.
4. Prueba desde otra red (por ejemplo, móvil conectado a datos con Tailscale):

   ```text
   http://NAS_TAILNET_IP:32400/web
   ```

   Inicia sesión en Plex y comprueba la reproducción. El resultado depende del cliente, plan de Plex, formato de conexión y ancho de banda. No hace falta publicar el puerto a Internet para la ruta privada compatible; no modifiques reglas existentes sin revisar otros usos.
5. Restringe conexiones mediante cortafuegos y controles de acceso de Tailscale. No publiques auth keys ni IP privadas reales.

## Operación si se vuelve a desplegar

- `lsblk -f` y `df -h`: discos y almacenamiento.
- `systemctl status plexmediaserver`: estado del servicio.
- `journalctl -u plexmediaserver --since today`: logs.
- `tailscale status` y `tailscale ping NAS_NAME`: conectividad.
- Copias de seguridad de datos y metadatos Plex (propuesta para una reconstrucción).

Consulta [runbook e inventario histórico (EN/ES)](docs/runbook.md). El sistema original ya no está disponible para repetir pruebas. No afirmo haber implementado RAID, transcodificación por hardware, benchmarks ni copias automáticas.

## Competencias

Raspberry Pi, equipos ARM, Linux, sistemas autohospedados, gestión de servicios, almacenamiento, redes privadas/VPN, control de acceso y diagnóstico.

Referencias: [Plex](https://support.plex.tv/articles/200264746-quick-start-step-by-step-guides/) · [Tailscale](https://tailscale.com/docs/how-to/quickstart).
