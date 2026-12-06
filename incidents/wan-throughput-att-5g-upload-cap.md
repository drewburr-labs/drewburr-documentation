# WAN Throughput: AT&T 5 Gig Upload Stuck at ~3 Gbps

**Status:** open. Download reaches plan speed; upload doesn't. Packet loss on the upload path is
confirmed as the limit (2026-12-06 BBR test), but where the loss happens isn't known yet.

## Summary

The plan is AT&T 5 Gig fiber, symmetric. Measured from kube05:

- **Download:** reaches the plan, peaking at 4.78 Gbps.
- **Upload:** levels off around 3 Gbps no matter how many servers or streams are used.

The AT&T gateway's own speed test shows 5 Gbps in both directions, so the fiber line itself is fine.
The loss happens somewhere between kube05 and the gateway's uplink.

Leading hypothesis (untested): the UDM sends to the AT&T gateway at 10 GbE, but the gateway can
only push 5 Gbps up the fiber. Upload bursts overflow the gateway's buffer, packets get dropped
(0.39% TCP retransmits measured), and TCP backs off. Download is unaffected because it goes from a
5G link up to 10G. The gateway's own test is unaffected because none of its traffic comes in
over the 10G port.

---

## Network path

All links are 10 GbE (confirmed in UniFi):

```
kube05 (VM 104) → pve05 → USW Pro HD 24 SFP+ 26
  → USW SFP+ 27 → UDM Pro Max SFP+ 11
  → UDM port 10 (WAN1) → AT&T gateway (IP passthrough) → fiber
```

- kube05: `eth0` 192.168.4.45/23, virtio, MTU 9000; `ens19` 192.168.6.190/24.
- kube05 has **two default routes**: `eth0` via 192.168.4.1 and `ens19` via 192.168.6.1 (from DHCP).
  DHCP also routes 1.1.1.1 and 8.8.8.8 via `ens19`. It's not clear this is intended.
- The README still describes a MikroTik CRS310 in the path. The MikroTik is gone, so that part of
  the README is out of date.

## Ruled out

| Suspect | How it was ruled out |
|---|---|
| kube05 VM / virtio / pve05 bridge | Same-host test from kube05 to storage01: **49.8 Gbps** with 1 stream, ~34 Gbps with 4–8 streams. Receiving: 35–38 Gbps. |
| A 2.5G link in the path | Every link is 10 GbE in UniFi. The early ~2.4 Gbps LAN numbers came from testing against kube02/kube03, which sit on 2.5GbE ProDesk hosts (pve02/pve03). |
| UDM features | IPS off, traffic identification off, region blocking off, the "Critical Apps Prioritization" QoS rule disabled, flow control off. These were already off before the tests started. |
| Other WAN traffic | Normal upload is about 40–50 Mbps. |
| Test servers capping each client | 9 servers tested one at a time add up to well over 5 Gbps upload. Run all together, they still total ~3 Gbps. |
| Peering between AT&T and other networks | Uploads to AT&T's own Ookla servers (Dallas, Cleveland) were no faster: 1.96–2.35 Gbps steady, peaks of 3.11–3.88 Gbps. |
| The AT&T line or its provisioning | The gateway's status page and built-in speed test both show 5 Gbps each way. |

## Results

### Download (Ookla CLI, kube05)

| Server | 2026-10-24 ~9:30 pm CDT | 2026-10-25 ~12:10 am CDT |
|---|---|---|
| Spectrum (2391) | 2392 Mbps | **4782 Mbps** |
| i3 Broadband (55143) | 2160 | 4574 |
| Gateway Fiber (30412) | 2219 | 4075 |
| Contabo (31860) | 1748 | 3724 |
| Elite Fiber (4557) | 2793 | 3452 |

Nothing changed on the network between those two runs, so the gap is most likely evening
congestion upstream. A later run landed in between, at 3.3–3.9 Gbps. The UDM's built-in test
showed 3.1 Gbps down / 2.03 Gbps up. That reads lower than traffic that went through the UDM, so
it isn't a useful measure of the line.

### Upload

| Test | Result |
|---|---|
| Single Ookla server, Ookla CLI | 1.0–1.8 Gbps |
| Single server, direct HTTP POST, 1 stream | 0.06–1.45 Gbps |
| 7 servers × 2 streams at once, 20 s (counted from kube05's NIC tx_bytes) | **~3.06 Gbps** over the best 10 s, 3.39 Gbps peak |
| AT&T Dallas, 8 connections | 1.96 Gbps steady, 3.11 Gbps peak |
| AT&T Dallas + Cleveland, 16 connections | 2.35 Gbps steady, 3.88 Gbps peak, **0.39% retransmits** |

### 2026-12-06: BBR vs cubic (packet loss confirmed as the limit)

Same 6 servers, 12 streams, 20 s per run, from kube05 on a Sunday around noon CST. Servers: AT&T
Dallas and Cleveland, plus Ookla 76538, 39895, 62631 and Contabo. **Goodput** is the bytes each
receiver acknowledged (`tcpi_bytes_acked`). It counts only data that got through: no resends, and
no other traffic on the node.

| Congestion control | Goodput steady | Goodput peak | Retransmits |
|---|---|---|---|
| cubic (default) | 2.05–2.17 Gbps | 3.16 Gbps | 0.17–0.19% |
| cubic, paced to 400 Mbps/stream (4.8 Gbps total) | 1.93 Gbps | 2.65 Gbps | 0.11% |
| **bbr** | **3.55–3.99 Gbps** | **4.55 Gbps** | 7.2–7.7% |

During one of the BBR runs, the UDM's WAN graph showed ~5 Gbps up for the first time, flapping
with ~2.5 Gbps. The UDM's WAN stats for 11:55–12:00 CST (the test window) show:

- **Max upload 4.93 Gbps.** The WAN carried essentially the full plan rate. This counts resends.
- **Packet loss 5.1%.** These are the UDM's own monitoring probes going out the WAN.
- **Latency 9–11 ms** (avg 9.7). Almost no rise under a saturated upload.

Loss without latency growth means packets are dropped rather than queued. That fits a rate limiter
near 5 Gbps with little burst tolerance (AT&T's gateway or network), or a very shallow buffer past
the UDM. The UDM's own probes being dropped puts the drop point at or after the UDM's WAN port.
In short: the capacity is there, but the drop behaviour stops loss-sensitive TCP (cubic) from
using it.

- **Loss is what holds upload back.** BBR doesn't slow down on loss, and it got ~1.8× cubic's
  goodput. Cubic reacts to every drop, so even ~0.15% loss keeps it near 2 Gbps.
- **The path really is dropping packets.** BBR drives loss to 7–9% at ~4 Gbps goodput, so there is a
  drop point below 5 Gbps of offered load, or a buffer too shallow for bursts.
- **Smoothing kube05's output didn't help.** Pacing cubic to 4.8 Gbps total didn't lower loss or
  raise throughput. That weakens the "10G→5G step-down overflows the gateway buffer" theory,
  unless bursts form again after kube05 (UDM forwarding batches packets). It may instead be a tight
  policer or random loss (optics, errors). Still unresolved.
- **The eth0 `tx_bytes` method overstates throughput.** It includes resends and other kube05 traffic.
  storage01 (NVMe-oF/NFS) uses the same eth0 and adds 1-second spikes of 5–8 Gbps. The October
  "~3 Gbps" cubic figures came from that counter. Goodput-based numbers are lower, ~2.1 Gbps on this
  run. Use goodput from now on.

Afterwards, `tcp_bbr` was unloaded. The system default was never changed: the test set BBR on its
own sockets only.

### 2026-12-06: dual-WAN load balancing (no change)

Idea: spread upload across both gateway links, with port 9 (2.5GbE copper, to the gateway's LAN
side) as WAN2. UDM set to Load Balancing, WAN1 67% / WAN2 33%. Same test as above, starting
18:27 UTC:

| Congestion control | Goodput steady | Peak | Retransmits | Single-WAN result |
|---|---|---|---|---|
| cubic | 2.28 / 2.31 Gbps | 3.13 | 0.12–0.24% | 2.05–2.17 Gbps |
| bbr | 4.08 / 3.80 Gbps | 4.51 | 8.9–9.0% | 3.55–3.99 Gbps |

The differences are within run-to-run noise, and loss is unchanged. As expected: UniFi balances
whole connections (each connection's upload and download stay on one WAN, because NAT requires
it), and both WANs end at the same gateway and the same 5 Gbps fiber. WAN2 traffic is also NATed
twice: passthrough gives the public IP only to the port 10 MAC, so the gateway NATs WAN2 traffic
itself.

`tracepath` can't show which WAN a flow used. Every destination shows `192.168.4.1` →
`192.168.250.254` (the gateway, which answers from its LAN address even in passthrough) →
`108.226.204.1`. The exception is 1.1.1.1, which goes out kube05's `ens19` into the VPN VLAN (the
DHCP-pushed route noted above). Only the UDM's per-WAN graphs show whether WAN2 carried test
traffic.

## Next steps

1. ~~**Set UDM port 10 (WAN1) to a fixed 5 GbE.**~~ Not possible: port 10 is SFP+ and only
   offers 1G or 10G. UDM port 9 (2.5GbE copper) is also cabled to the AT&T gateway, but using it as
   the WAN would cap both directions at 2.5 Gbps, below today's numbers.
2. ~~**Try BBR on kube05.**~~ Done 2026-12-06: ~1.8× cubic, confirming loss is the limit (see above).
3. **Find where the drops happen.** Check the error and drop counters on UDM port 10, and the
   AT&T gateway's interface stats, before and after a BBR run. Reading the UDM via the UniFi API key
   (the one external-dns uses) needs Drew's OK.
4. **BBR rollout: planned, but deferred.** See [BBR rollout plan](#bbr-rollout-plan). Nothing in
   the cluster currently uploads enough to hit the limit.
5. **Replace the AT&T gateway with an SFP+ fiber module in the UDM.** This takes the gateway out
   of the path. AT&T doesn't support it and setup is involved; only worth it if the drops turn out to be in the gateway.

## BBR rollout plan

**Recommendation: don't roll it out now.** BBR's gain was measured with a synthetic test: 12 streams
saturating the uplink. Real workloads don't come close to the limit, and switching the node default
puts the storage path at risk.

### Inventory (2026-12-06)

| Host | OS / kernel | TCP / qdisc | `tcp_bbr` available |
|---|---|---|---|
| kube01 (control-plane, etcd) | Ubuntu 26.04.1 / 7.0.0-38 | cubic / fq_codel | yes (module) |
| kube02 | Ubuntu 24.04.4 / 7.0.0-34 | cubic / fq_codel | yes |
| kube03 | Ubuntu 24.04.4 / 7.0.0-34 | cubic / fq_codel | yes |
| kube05 (k3s agent) | Ubuntu 24.04.4 / 7.0.0-31 | cubic / fq_codel | yes |
| storage01 | Ubuntu 24.04.3 / 6.8.0-137 | cubic / fq_codel | yes |

No host sysctls or kernel modules are managed from this repo today. Each node's
`/etc/sysctl.d` and `/etc/modules-load.d` were set up by hand, and k3s uses
`/etc/rancher/k3s/config.yaml` on each node.

### Who actually uploads to the internet

| Workload | Node | Egress path | Peak upload, last 30 days | Would BBR help? |
|---|---|---|---|---|
| qbittorrent, qbittorrent-alt | kube05 | Multus macvlan `vpn-secure` on `ens19` (VLAN 6) → UDM WireGuard client → self-hosted VPN server | **147 Mbps** (`ens19` tx, 1 m rate) | No. Uploads run far below the limit, the tunnel and VPN server's uplink cap it first, and many peers use uTP (UDP), which TCP congestion control doesn't touch. |
| Plex remote streams | kube05 (Plex) via ingress-nginx-external (kube02/03/05) | Pod network → host SNAT → WAN | Not separable from LAN traffic on `eth0`; each stream is tens of Mbps | Unlikely. A single cubic flow tolerates ~0.15% loss at these rates. |
| Everything else (game servers, Harbor, backups) | various | WAN or LAN only | small | No |

The 30-day peak on kube05 `eth0` (3.34 Gbps) is today's test plus LAN storage traffic. storage01 is
the LAN's biggest sender (6.8 Gbps peak), all of it LAN traffic.

### Why not just change the node default

- **It also changes the storage path.** `net.ipv4.tcp_congestion_control` on the host sets the
  default for the host's network namespace. That includes in-kernel NVMe-oF/TCP and NFS client
  sockets to storage01, which run at 35–50 Gbps on pve05. BBR on that path is untested. Given the
  storage incident history (`incidents/storage01-*`), it isn't worth risking for no measured gain.
- **Pods inherit it too.** New network namespaces copy the host default when they're created, so
  every pod started afterwards switches. Existing pods keep cubic until they restart, so the change
  rolls out unevenly.
- **It hurts other traffic.** BBRv1 drove 7–9% loss on the uplink in testing and takes bandwidth
  from cubic flows: every other device in the house uploading at the same time.

### If a workload ever needs it: per-pod, through GitOps

This changes only the pods that ask for it. The host default and the storage path stay on cubic.

1. **Pick the workload and prove it's limited by loss.** Its upload should sit near the 2–3 Gbps
   cubic ceiling, not far below it.
2. **Load the module at boot, on the nodes that pod can run on.** Write `tcp_bbr` to
   `/etc/modules-load.d/bbr.conf` and run `modprobe tcp_bbr`. Record this in each server's README.
   Loading the module changes no behaviour by itself.
3. **Allow the sysctl in the kubelet, on the same nodes.** In `/etc/rancher/k3s/config.yaml`:
   ```yaml
   kubelet-arg:
     - "allowed-unsafe-sysctls=net.ipv4.tcp_congestion_control"
   ```
   Then restart k3s, one node at a time: drain first for agents, and keep etcd quorum in mind for
   kube01–03. It counts as an "unsafe" sysctl only because Kubernetes doesn't list it as safe; it is
   scoped to the pod's own network namespace.
4. **Opt the pod in through its chart values** (ArgoCD sync, never `kubectl`):
   ```yaml
   podSecurityContext:
     sysctls:
       - name: net.ipv4.tcp_congestion_control
         value: bbr
   ```
   Then check from the node:
   `sudo nsenter -t <pod-pid> -n sysctl net.ipv4.tcp_congestion_control`
   and `ss -ti` inside the pod's network namespace, which shows `bbr` per connection.
5. **Measure before and after.** Use `ookla_up.py` goodput for the line. For the workload, compare
   its own upload graphs, and watch the UDM's WAN loss and latency for side effects on other devices.

**Rollback:** remove the sysctl from the values and sync, and the pod restarts on cubic. The kubelet
flag and the loaded module are harmless if left in place.

## Test tooling

All of this lives on kube05 in `/tmp`. systemd-tmpfiles (`D /tmp ... 30d`) deletes files there
after 30 days unused, and a reboot wipes it. As of 2026-12-06, `speedtest` and `ul.bin` are gone;
only `ookla_up.py` was rebuilt.

- `/tmp/speedtest`: Ookla CLI 1.2.0 static build (sha256 prefix `5690596c54ff9bed`). Run with
  `--accept-license --accept-gdpr`. Leave it in place after tests. If it's missing, re-download it
  from install.speedtest.net.
- `/tmp/ookla_up.py`: uploader that speaks Ookla's raw TCP protocol (`HI`, then `UPLOAD <n> 0`
  on port 8080). Needed for AT&T's servers, which only accept that protocol. Usage:
  `sudo python3 /tmp/ookla_up.py <secs> <streams> <cc|-> <pace_mbps_per_stream|0> host:8080 ...`.
  It reports goodput (`bytes_acked`), eth0 TX and per-socket retransmits. sudo is needed to set
  `bbr` per socket, and `sudo modprobe tcp_bbr` must run first. AT&T server IPs:
  12.255.189.71 (Dallas) and 12.255.191.197 (Cleveland).
- `/tmp/ul.bin`: 1 GB sparse file used as the HTTP upload payload.

Notes:

- The AT&T St. Louis Ookla server (68610) answers ping, then fails with "Cannot read" every time.
  Use the others listed above.
- Ookla rate-limits after about 20 CLI runs in an hour ("Too many requests received"). To get around
  that, send a direct HTTP upload to
  `https://server-<id>.prod.hosts.ooklaserver.net:8080/upload` (some servers use their own
  hostname on `:8080/upload`), streaming the file with `curl -T` (not `--data-binary`).
- Count aggregate throughput from `/sys/class/net/eth0/statistics/tx_bytes` (or `rx_bytes`),
  sampled every second, not from the tools' own totals. Start all streams at the same moment;
  staggered tests barely overlap and give a misleading peak.
- The workstation NIC (`enp9s0`) is 1 GbE, so it can't be the 10G test peer. pve05 is the only
  10G host, so there's no 10G LAN peer outside it either.
