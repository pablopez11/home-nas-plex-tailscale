# Raspberry Pi Home NAS · Plex & Tailscale

[Español](README.es.md)

A small-scale self-hosted media server I built in 2025 using a Raspberry Pi 4 with 2 GB of RAM and Raspbian. It centralized home media with Plex and private remote connectivity through Tailscale.

## Scope

**Project status: completed and decommissioned.** The Raspberry Pi has since been sold, so this is a retrospective case study, not a live service.

| Hardware / software | Historical setup |
|---|---|
| Year | 2025 |
| Compute | Raspberry Pi 4 |
| RAM | 2 GB |
| Operating system | Raspbian (exact version not retained) |
| Media server | Plex Media Server |
| Private networking | Tailscale |

The project demonstrates deploying and operating services on a resource-constrained single-board computer. Exact storage layout, package versions, playback performance and remote-access configuration were not retained. The architecture and walkthrough below are reconstructed reference material, not a verified copy of the original configuration.

## Architecture

```mermaid
flowchart LR
    A["Local client"] -->|"Home LAN"| B["Raspberry Pi 4 · Plex :32400"]
    C["Remote laptop / phone"] -->|"Tailscale private network"| B
    B --> D[("Media storage")]
    B --> E[("Plex metadata / config")]
```

Plex handles indexing and playback. Tailscale connects authorized nodes through an encrypted private network. Keep Plex authentication enabled; network reachability does not replace account access. No public Plex port forwarding is required for the private Tailscale route described here, if the client and host are supported and configured appropriately.

## Deployment walkthrough (Raspbian / ARM reference)

1. Install a supported Raspberry Pi OS/Raspbian release appropriate for the device architecture; keep it updated and attach dedicated media storage. Choose a stable mount path, e.g. `/srv/media`. Example layout:

   ```text
   /srv/media/
     movies/
     tv/
     music/
   ```

   Use proper persistent mounts and read permissions for the Plex service. Do not use recursive world-writable permissions or change ownership of existing disks without understanding the consequences.

2. Download **Plex Media Server**, not the desktop client, from [Plex Downloads](https://www.plex.tv/media-server-downloads/). For a reconstruction, determine the architecture and choose a package compatible with the exact installed OS and architecture (ARM rather than x86). The original package version and 32/64-bit OS variant were not recorded. Follow the vendor instructions; a Debian-family system service is commonly named `plexmediaserver`.

   ```bash
   systemctl status plexmediaserver
   ```

   On the server, open `http://127.0.0.1:32400/web` and complete the initial setup with your Plex account. If headless, use a trusted LAN/SSH workflow from the official instructions. Add libraries pointing at your media paths, then test playback of content you are allowed to host.

3. Install Tailscale with its [Linux instructions](https://tailscale.com/kb/1031/install-linux). On the server:

   ```bash
   sudo tailscale up
   tailscale status
   tailscale ip -4
   ```

   Authorize the NAS and remote client in the same tailnet. Apply least-privilege access controls allowing the intended users/devices to reach TCP 32400. Don't publish the Tailscale IP, auth keys or personal device names.

4. On an authorized device outside your home network, connect Tailscale and test the server by entering its MagicDNS name (if enabled) or tailnet IP in the Plex web endpoint:

   ```text
   http://NAS_TAILNET_IP:32400/web
   ```

   Keep Plex authentication and follow the Plex client connection/security requirements. Playback availability can vary with client, Plex plan/account rules, secure connection settings, bandwidth and media format. A working TCP connection alone does not guarantee playback.

5. Avoid opening the router's public Plex port merely for this reference route. If removing any existing port forwarding/UPnP rule, verify your other clients and requirements first. Restrict services to intended LAN and Tailscale clients with the host firewall and tailnet access policy.

## Operational checks for a future recreation

| Task | Example |
|---|---|
| Check storage | `lsblk -f`, `df -h` |
| Verify Plex service | `systemctl status plexmediaserver` |
| Review logs | `journalctl -u plexmediaserver --since today` |
| Check Tailscale | `tailscale status`, `tailscale ping NAS_NAME` from client |
| Check listening socket | `ss -lntp`, where available |
| Backup | Media inventory + separate backups of Plex configuration/metadata |

See [troubleshooting and historical inventory](docs/runbook.md). The original server is no longer available for retesting. RAID, hardware transcoding, benchmarking and automated backups are not claimed as already implemented.

## Skills demonstrated

Raspberry Pi · ARM-based single-board computers · Linux administration · media server configuration · service management · private networking and VPN · storage organization · troubleshooting · access control

## References

- [Plex Media Server setup](https://support.plex.tv/articles/200264746-quick-start-step-by-step-guides/)
- [Tailscale quickstart](https://tailscale.com/docs/how-to/quickstart)
- [Tailscale installation on Linux](https://tailscale.com/kb/1031/install-linux)
- [Plex data directory](https://support.plex.tv/articles/202915258-where-is-the-plex-media-server-data-directory-located/)
