# The Isle (Evrima)

Password-protected dedicated server, from
[Auhrus/theisle-evrima-docker-server](https://github.com/Auhrus/theisle-evrima-docker-server).
Players find it in the in-game server browser as **drewburr**.

| Piece | Value |
|---|---|
| Image | `ghcr.io/auhrus/theisleevrima`, pinned by digest (upstream only publishes `latest`). Runs as uid 1000 |
| Service | `LoadBalancer` `the-isle`, MetalLB `192.168.4.70`, `udp/7777` (game) and `tcp/10000` (join queue) |
| Router | UniFi port forward, WAN1: `udp/7777` and `tcp/10000` -> `192.168.4.70` (not in git; set by hand) |
| Config | [files/Game.ini](files/Game.ini) |
| Password | `password` in Secret `the-isle-server`, namespace `shared-secrets` |
| Data | PVC `server`, 20Gi `zfs-nvmeof`: game files and saves (`TheIsle/Saved/PlayerData`). Not backed up |

## Password

This repo is public, so the password is never committed. ESO fills it into
`Game.ini`. Create it once, **before** the first sync:

```sh
kubectl --context drewburr -n shared-secrets create secret generic the-isle-server \
  --from-literal=password='<password>'
```

Read it back:

```sh
kubectl --context drewburr -n shared-secrets get secret the-isle-server -o jsonpath='{.data.password}' | base64 -d
```

To change it, update that secret, wait for ESO (up to 1 h), then restart the
Deployment in ArgoCD.

## Config changes

Edit `files/Game.ini` and push; the pod restarts by itself. The file on the
volume is replaced at every start, so edits made there are lost. Keep comments
out of it: ESO and the game both parse the file.

To add an admin, put `AdminsSteamIDs=<SteamID64>` under
`[/Script/TheIsle.TIGameStateBase]`, one line per admin. The upstream sample
config makes a stranger's Steam ID an admin; don't copy that line.

Keep `bQueueEnabled=true`: the startup and readiness probes use the queue port.

## Game updates

SteamCMD checks for updates at every start. After a game patch, restart the
Deployment in ArgoCD, otherwise updated clients can't join.
