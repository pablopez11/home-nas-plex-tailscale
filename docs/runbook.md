# Homelab runbook / Guía operativa

## Historical inventory / Inventario histórico

The original deployment was decommissioned and the board sold; missing values are not currently recoverable from the host. / El despliegue original se desmontó y se vendió la placa; los datos que faltan no pueden recuperarse del equipo.

| Field / Campo | Value / Valor |
|---|---|
| Year / Año | 2025 |
| Status / Estado | Decommissioned / Desmontado y vendido |
| OS family / Familia SO | Linux |
| Distribution / Distribución | Raspbian (exact release not retained / versión exacta no conservada) |
| Hardware / Equipo | Raspberry Pi 4 |
| RAM | 2 GB |
| Disk capacity and layout / Capacidad y esquema | Not retained / No conservado |
| Plex version | Not retained / No conservado |
| Tailscale version | Not retained / No conservado |
| Backup strategy / Copias | Not retained / No conservado |

## Validation plan for a recreated setup / Plan de comprobación para una reconstrucción

These are proposed checks, not results from 2025. / Son comprobaciones propuestas, no resultados del proyecto de 2025.

- [ ] Local Plex library opens and sample media plays / Reproducción en LAN.
- [ ] NAS and client can reach each other through tailnet / Conexión Tailscale.
- [ ] Remote playback from a different network / Reproducción desde otra red.
- [ ] Unauthorized devices cannot reach Plex / Acceso restringido.
- [ ] Service and mounts work after reboot / Reinicio.
- [ ] Backup and restore tested / Copia y restauración probadas.

## Troubleshooting / Diagnóstico

- **Plex unavailable:** confirm service, storage mounts and listening port; check logs. / Comprueba servicio, discos, puerto y logs.
- **Library empty:** verify mount availability, path and service read permissions. / Comprueba montaje, ruta y permisos de lectura.
- **Tailnet unreachable:** confirm both devices are online and authorized, then check access policy and firewall. / Revisa dispositivos, política y cortafuegos.
- **Remote playback stutters:** check client playback info, direct play versus transcoding, throughput and server load before changing settings. / Revisa calidad de reproducción, transcodificación, conexión y carga.
- **Backup:** Plex config/metadata and media are separate valuable data. Store copies outside the NAS and test restores. / Conserva copias fuera del NAS y verifica restauraciones.

Publish only sanitized output. Do not include authentication credentials, device IDs, personal content, disk serials or public/private addresses.
Publica solo evidencias anonimizadas: sin claves, identificadores, direcciones ni contenido privado.
