# Game relay

Room-code relay for online games, from
[drewburr-labs/game-relay](https://github.com/drewburr-labs/game-relay). Saucer
Showdown plays through it. Nothing on disk, one replica, UDP only.

| Piece | Value |
|---|---|
| Image | `ghcr.io/drewburr-labs/game-relay` (public), `latest` with `imagePullPolicy: Always` |
| Key | `RELAY_KEY`, from Secret `relay-key`, copied by ESO from `game-relay-key` in `shared-secrets` |
| Service | `LoadBalancer` `relay`, MetalLB `192.168.4.68`, `udp/24680`, `externalTrafficPolicy: Local` |
| DNS | `relay.drewburr.com` and `saucer.drewburr.com`, both CNAME `ip.drewburr.com`, created by external-dns (cloudflare-service) |
| Metrics | `tcp/24681` (`/metrics`, `/healthz`) on ClusterIP `relay-metrics` only; ServiceMonitor `relay`, so Prometheus `job="relay-metrics"`, `namespace="game-relay"` |
| Dashboard | Grafana "Game relay" (uid `game-relay`). Edit `files/gen-dashboard.py`, then regenerate `files/relay-dashboard.json` |
| Router | UDM port forward **WAN udp/24680 -> 192.168.4.68:24680** (not in git; set by hand) |

`externalTrafficPolicy: Local` keeps real client addresses, which the relay's
per-address limit (20 wrong room codes per minute) depends on.

**`saucer.drewburr.com` is still needed.** `HOST_NAME` in `relay_protocol.gd`
(game-relay, and Saucer Showdown's copy in `relay/`) is `saucer.drewburr.com`,
so shipped game builds connect there. Remove it from `service.hostnames` only
after games use `relay.drewburr.com`. external-dns runs `upsert-only`, so
removing it here won't delete the Cloudflare record; delete that by hand.

To pick up a new image, restart the pod (ArgoCD: Restart on the Deployment).
Games newer than the relay are refused, so do that before releasing a game that
uses a newer `VERSION` of `relay_protocol.gd`.

## Restarts

Games using protocol version 3 carry on after a restart: players reconnect
within 60 s and the new pod rebuilds their rooms, as long as `RELAY_KEY` is the
same. Version 2 games end when the pod stops.

A restart overlaps the two pods (`maxSurge: 1`, `maxUnavailable: 0`): the new
one is up before the old one is asked to stop, so players only wait for one
reconnect, not for an image pull and a start. The old pod keeps its players'
existing connections for its last few seconds (Cilium sends established flows
to a terminating pod); new connections go to the new one. Both pods should be
on the same node (the Deployment asks for that), because MetalLB moves the IP
to wherever the ready pod is. If they end up apart, the IP moves as soon as
the old pod stops being ready, and the players' answers to its handover go to
the new pod, which drops them. Their games still get back in, but only after
the client's 10 s wait for the handover, and they're told packets may have
been lost (Saucer Showdown resyncs). Version 2 games find out after their 20
to 30 s timeout, and end.

For a moment, while the old pod stops, someone joining by code can reach the
new pod before the room has moved and be told there's no such game. Trying
again works.

The key is made once, by hand, **before** this chart is synced with it:

```sh
kubectl -n shared-secrets create secret generic game-relay-key \
  --from-literal=key="$(openssl rand -hex 32)"
```

Without it the sync stops at the ExternalSecret and the running relay stays up.
To change the key, replace that secret, wait for ESO (up to 1 h) and restart the
pod. That ends every game running at the time. Keep it secret: whoever has it
can take a player's place in a room.

## History

Replaced the `saucer-showdown` app (namespace `saucer-showdown`, image
`ghcr.io/drewburr-labs/saucer-showdown-relay`) when the relay moved out of the
Saucer Showdown repo. Same IP and port, so the port forward carried over.

## Check it

From a game-relay checkout:

```sh
godot --headless --path . --import
godot --headless --path . --script res://relay_probe.gd -- relay.drewburr.com
```

Opens a room, checks a different game id can't join it, joins, and passes a
packet each way. The k8s probes hit `/healthz` on the metrics port, which only
shows the process is up; this probe is the real end-to-end check.
