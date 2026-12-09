# Fluxer

Self-hosted chat (text, voice, video) at <https://fluxer.drewburr.com>, deployed
from the official chart (`oci://ghcr.io/fluxerapp/charts/fluxer`) by the
`drewburr-apps` ApplicationSet into the `fluxer` namespace.

Upstream operator docs: <https://docs.fluxer.com/operator/kubernetes/>

## Shape

One pod. `fluxerd` supervises Postgres 17, NATS, Meilisearch, LiveKit and the
app services inside it. It cannot run more than one replica: node drains and
upgrades mean a few minutes of downtime (shutdown grace is 130s).

| Piece | Where |
|-|-|
| Web/API/WebSocket | Ingress `fluxer.drewburr.com` on `nginx-external` → Service `fluxer:8080` (proxy mode) |
| Voice (LiveKit) | Service `fluxer-voice`, MetalLB `192.168.4.69`, 7881/TCP + 7882/UDP |
| Data (DB, search, uploads, generated keys) | StatefulSet PVC, 50Gi `zfs-nvmeof` (xfs) |
| Backups | Daily at 03:00, keep 7, on a 20Gi `zfs-nvmeof` PVC (same pool as data: not off-box) |

Runs as uid/gid 65532, non-root, read-only root FS, all caps dropped. Proxy
mode needs no sysctls or hostPorts.

## After first sync

1. **Router port-forwards** for voice: UniFi policy "Fluxer Voice", WAN1,
   7881,7882 → `192.168.4.69`. Use WAN1 only: the public IP sits on WAN1, and
   WAN2 is double-NATed by the AT&T gateway. LiveKit finds the public IP via STUN; if calls connect but
   carry no media, set `voice.publicIP` explicitly. LAN clients reach voice via
   the public IP, so this relies on hairpin NAT.
2. **First admin**: get a setup token and open the URL it prints.

   ```sh
   kubectl --context drewburr -n fluxer exec fluxer-0 -- fluxerd setup-token
   ```

3. Optional: SMTP (`FLUXER_EMAIL_*`) and OIDC via Authentik (`FLUXER_SSO_*`).
   Non-secret settings go in `fluxer.config`; secrets go in a Secret named by
   `fluxer.existingSecret` (the chart refuses secrets in `config`). Use an
   ExternalSecret from `shared-secrets`, like `plex/unpackerr`.

## Upgrades

The chart and image version are pinned in `Chart.yaml`; upstream releases
several times a day. Before bumping, read the release notes.

- **No rollback.** Fluxer backs up the DB before each upgrade, but older code
  cannot run against a migrated DB. Reverting the pin means restoring a backup.
- **Persistence values are install-time only.** Growing the data PVC is a
  manual edit of the PVC, not a values change.
