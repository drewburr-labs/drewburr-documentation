# Plex Battlemage HW Transcoding Shim

Custom Plex image published as `ghcr.io/drewburr-labs/plex:latest`. The image adds a small ABI shim that lets Plex's bundled Battlemage-capable iHD driver relocate inside the musl-based Plex Transcoder runtime. The k8s deployment at `k8s/plex/plex/values.yaml` points at this image.

**Status (2026-04-19):** deployed; HW decode + HW encode confirmed working on an Intel Arc B570 (Battlemage, `8086:e20c`, xe kernel driver) on kernel 6.17.0-20-generic.

**Base re-audit (2026-12-06):** re-checked `plexinc/pms-docker:latest` (amd64 digest `sha256:c2b5bba3…`, PMS **1.43.6.11212**, pushed to Docker Hub 2026-12-01). Same 19 symbols still missing from `libgcompat.so.0`. **Shim still required.** Rebuild pending merge; post-deploy HW transcode check not yet done. See [Base-image audit log](#base-image-audit-log).

**Base re-audit (2026-10-26):** re-checked `plexinc/pms-docker:latest` (digest `sha256:32dead43…`, PMS **1.43.5.11079**, pushed to Docker Hub 2026-10-26). Same 19 symbols still missing from `libgcompat.so.0`, including the whole `__isoc23_*` family. **Shim still required.** Rebuilt against this base, deployed, HW transcode verified on the B570. See [Base-image audit log](#base-image-audit-log).

**Base re-audit (2026-09-19):** re-checked `plexinc/pms-docker:latest` (digest `sha256:e0ab2739…`, PMS **1.43.4.10903**). Same 19 symbols still missing from `libgcompat.so.0`, including the whole `__isoc23_*` family. **Shim still required.** Image `ghcr.io/drewburr-labs/plex:latest` (`sha256:4f2a2dbb…`, built 2026-09-20 02:24Z by run 35483859610) already carries this base. See [Base-image audit log](#base-image-audit-log).

**Base re-audit (2026-08-06):** re-checked `plexinc/pms-docker:latest` (digest `sha256:5bc1d13f…`, PMS **1.43.3.10861**). No change from the June audit — the `__isoc23_*` family is still missing from `libgcompat.so.0`. **Shim still required.** See [Base-image audit log](#base-image-audit-log). Rebuilt against this base; shim retained.

**Base re-audit (2026-06-20):** re-checked `plexinc/pms-docker:latest` (digest `sha256:c37106c5…`, PMS binary dated 2026-05-02). The bundled `libgcompat.so.0` has **partially** caught up but the shim is **still required** — see [Base-image audit log](#base-image-audit-log) below. Rebuilt against this base; shim retained.

## The bug this works around

Plex `1.43.1.10611-1e34174b1` bundles a Battlemage-capable iHD driver at `/config/Library/Application Support/Plex Media Server/Drivers/imd-a5431fbbff9ce9568f94ae21-linux-x86_64/dri/iHD_drv_video.so` (dated 2026-04-16, `intel-media-driver 25.2.6`).

Plex Transcoder is **musl**-linked (`ld-musl-x86_64.so.1`) and loads glibc-linked libraries via `libgcompat.so.0` as a shim. Plex's latest rebuild updated the bundled iHD driver (and its transitive deps like the system `libstdc++.so.6`) to binaries compiled against glibc ≥2.38 headers, which emit references to symbols Plex's bundled `libgcompat.so.0` does not export:

- C23 wrappers: `__isoc23_strtoul`, `__isoc23_strtol`, `__isoc23_strtoll`, `__isoc23_strtoull`, `__isoc23_fscanf`, `__isoc23_sscanf`
- FORTIFY wrappers: `__memcpy_chk`, `__memset_chk`, `__strcpy_chk`, `__snprintf_chk`, `__vsnprintf_chk`, `__vasprintf_chk`, `__printf_chk`, `__fprintf_chk`, `__sprintf_chk`, `__realpath_chk`, `__read_chk`, `__memmove_chk`, `__wmemcpy_chk`, `__wmemset_chk`, `__mbsnrtowcs_chk`, `__mbsrtowcs_chk`, `__open_2`, `__openat_2`, `__open64_2`, `__openat64_2`
- Recent libc additions: `arc4random`, `arc4random_buf`, `arc4random_uniform`, `getentropy`, `secure_getenv`
- `_Float128` numerics: `strfromf128`, `strtof128`
- Dynamic loader API: `_dl_find_object`

Without the shim, the musl loader refuses to relocate the iHD driver and libva init fails with:

```text
libva: dlopen of .../iHD_drv_video.so failed:
  Error relocating .../iHD_drv_video.so: __isoc23_strtoul: symbol not found
Failed to initialise VAAPI connection: -1 (unknown libva error).
```

Filed upstream on the Plex forum: <https://forums.plex.tv/t/bundled-ihd-driver-references-glibc-symbols-not-exported-by-libgcompat-vaapi-init-fails-on-arc-b570/938129>. The workaround should be deleted the moment Plex rebuilds `libgcompat.so.0` against a current glibc.

## How the shim works

`isoc23_shim.c` exports each missing symbol and forwards it to the non-FORTIFY / non-C23 equivalent. `Dockerfile` builds it with `gcc:14` against glibc (not musl — it needs to run inside Plex's glibc-based container alongside the musl transcoder), drops the `.so` into `/usr/lib/plexmediaserver/lib/libisoc23shim.so.0`, and `entrypoint.sh` wraps Plex's `/init` with `LD_PRELOAD` set so the driver's undefined refs resolve against the shim before falling through to `libgcompat.so.0`.

FORTIFY wrappers drop the bounds argument and forward to the plain function — the runtime bounds-check becomes a no-op. Safe for the callers we care about (driver init, locale parsing); not a drop-in for code that genuinely relies on `__*_chk` for overflow enforcement. `arc4random*` and `getentropy` are backed by `/dev/urandom`. `strfromf128` is stubbed to empty-string, `strtof128` forwards to `strtold` (cast through `__float128` so the x86_64 ABI matches the real symbol). `_dl_find_object` returns `-1` so libgcc_s falls back to `dl_iterate_phdr` for unwinding.

### Gotcha: glibc 2.38+ self-redirects plain strto\*() to the C23 name

The most subtle bug in this shim is that with `gcc:14` + glibc 2.38+, simply calling `strtoul(...)` inside the shim does **not** call the plain symbol. The header declares:

```c
extern unsigned long strtoul (...) __asm__("__isoc23_strtoul");
```

…via `__REDIRECT_NTH` whenever `_GNU_SOURCE` (or any feature-test macro that pulls in C2x/C23 support) is set. The compiler emits the call as a reference to `__isoc23_strtoul` — which is the exact symbol the shim exports. Under `LD_PRELOAD` the resolved target is our own function, so the forwarding path becomes:

```text
__isoc23_strtoul  →  our shim  →  "strtoul"  →  __isoc23_strtoul  →  …
```

…infinite recursion, 99% CPU. Bash hung in `40-plex-first-run` on the first preferences-file parse the first time we deployed.

Fix (already applied): reach the pre-C23 symbol via an explicit `asm()` label on a renamed extern prototype, the same trick used for the scanf family:

```c
extern unsigned long plain_strtoul(const char *, char **, int)
    __asm__("strtoul");

unsigned long __isoc23_strtoul(const char *nptr, char **endptr, int base) {
    return plain_strtoul(nptr, endptr, base);
}
```

When auditing the shim after a Plex rebuild, verify no new wrapper has slipped back into the same pattern. `objdump -d libisoc23shim.so.0` should show each `__isoc23_*` jumping to the plain symbol's PLT slot, not back to its own.

## Deployment dependencies

### 1. `LD_PRELOAD` set by `entrypoint.sh`

The wrapper exports `LD_PRELOAD=/usr/lib/plexmediaserver/lib/libisoc23shim.so.0` before `exec /init`. The shim is glibc-linked; it works because Plex's musl loader + libgcompat pick it up during the driver `dlopen`.

### 2. AppArmor Unconfined on the plex container

`cri-containerd`'s default AppArmor profile denies DRM ioctls on the xe driver — `DRM_IOCTL_VERSION` returns `ECANCELED` and libva can't even open the device. The helm values at `k8s/plex/plex/values.yaml` set:

```yaml
securityContext:
  appArmorProfile:
    type: Unconfined
```

only on the plex container. The `mkdir` initContainer keeps the default profile.

### 3. Env var conventions

The image is based on `plexinc/pms-docker:latest`, not linuxserver, so env vars follow the plexinc convention: `PLEX_UID` / `PLEX_GID` (not `PUID` / `PGID`), and `CHANGE_CONFIG_DIR_OWNERSHIP: 'false'` to avoid chowning the 80 Gi config volume on every start (`fsGroup: 1001` handles ownership).

## Build pipeline

`.github/workflows/docker-plex.yml` builds on every push to `main` that touches `docker/plex/**` and publishes `ghcr.io/drewburr-labs/plex:latest`.

## Operational notes

- **Do not `rmmod` / unbind the xe driver to recover from a hung GPU.** On Battlemage with kernel 6.17.0-20, the driver's `.remove()` path deadlocks against a hung GT and takes the node offline — recovery requires a cold power cycle. See [`incidents/kube05-xe-unbind-lockup.md`](../../incidents/kube05-xe-unbind-lockup.md) for the full write-up. Use drain + reboot instead.

- **When Plex ships a new Transcoder build**, re-audit the shim. Run `nm -D --undefined` against the live `iHD_drv_video.so`, the system `libstdc++.so.6` and `libgcc_s.so.1` (as of 1.43.5 it is `libstdc++`, not the driver, that references the shim symbols) inside the running container, diff against what musl + libgcompat + the shim provide, and add any new unresolved symbols. The list above was enumerated iteratively — a silent new dependency would present as "libva init fails" after an image bump, not as a relocation error at load time.

- **Delete this shim when upstream fixes libgcompat.** Revisit after each Plex beta; monitor the forum thread linked above.

## Base-image audit log

### 2026-12-06 — `plexinc/pms-docker:latest` (PMS 1.43.6.11212-fa660d0cd, amd64 image digest `sha256:c2b5bba3…`)

Pulled the new base locally, extracted `libgcompat.so.0` (`sha256:b0cf3fea…`), built the shim with `gcc:14`, and diffed exports. Result identical to 2026-10-26: of the shim's 34 exports, 15 are exported by `libgcompat`, the same 19 are still missing — `__isoc23_*` (6), `__wmemcpy_chk`/`__wmemset_chk`/`__mbsnrtowcs_chk`/`__mbsrtowcs_chk`, `__openat_2`/`__openat64_2`, `arc4random*`/`getentropy` (4), `strfromf128`/`strtof128`, `_dl_find_object`. **Shim still required.**

Per the October note, also diffed the base's system libraries: `libstdc++.so.6.0.33` (unchanged GCC 14 build) references 17 shim exports, including the load-fatal `__isoc23_strtoul`; `libgcc_s.so.1` references `_dl_find_object` and `__memset_chk`. The iHD driver lives in `/config` and is downloaded by PMS at runtime, so it can only be audited on the live pod after deploy.

### 2026-10-26 — `plexinc/pms-docker:latest` (PMS 1.43.5.11079-b3b13e506, image digest `sha256:32dead43…`)

Pulled the new base locally, extracted `libgcompat.so.0`, and diffed its `nm -D --defined-only` exports against the 34 symbols the locally built shim exports. Result identical to 2026-09-19: 15 exported by `libgcompat` (shim redundant for those), the same 19 still missing — `__isoc23_*` (6), wide/multibyte `__*_chk` (4), `__openat_2`/`__openat64_2`, `arc4random*`/`getentropy` (4), `strfromf128`/`strtof128`, `_dl_find_object`. **Shim still required.**

**Post-deploy verification (2026-10-26, image `sha256:9d56083c…` built by run 40439122798):** pod restarted, `/identity` reports 1.43.5.11079. HW transcode confirmed on the B570: a forced HLS transcode of a 4K HEVC title ran with `-hwaccel:0 vaapi`, `-init_hw_device vaapi=vaapi:/dev/dri/renderD128,driver=iHD`, `scale_vaapi`, and `h264_vaapi` encode, and PMS logged `Format vaapi chosen by get_format()` / `requires hwaccel initialisation` during codec probing.

Live-driver symbol diff: the driver is still `imd-bf5e5022114b0ec9fec237e2` (iHD 25.2.6, `sha256:7a215310…`, unchanged since the 1.43.4 bump; `NEEDED`: `libgcompat.so.0`, `libigdgmm.so.12`, `libc.so`). Of its 237 undefined refs, everything resolves against musl + libgcompat + libva + libdrm except 25 GmmLib symbols supplied by `libigdgmm.so.12`. **The driver itself no longer references any shim symbol.** What does is the system `/usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.33` (GCC 14) that the driver pulls in transitively — it references 18 shim exports, including the load-fatal `__isoc23_strtoul`, plus `strfromf128`, `strtof128`, `arc4random`, `getentropy`, `_dl_find_object`, `__openat_2`, and the wide/multibyte `__*_chk` family. So the shim is still load-bearing, via `libstdc++` rather than `iHD_drv_video.so`. Future audits should diff `libstdc++.so.6` and `libgcc_s.so.1` as well as the driver.

Upstream changelog for 1.43.5 is unrelated to the transcoder runtime (network/IPv6, security hardening for proxied requests, HLS playlist crash fix, eMudhra CA distrust).

### 2026-09-19 — `plexinc/pms-docker:latest` (PMS 1.43.4.10903-e5521bd8c, image digest `sha256:e0ab2739…`)

Extracted `libgcompat.so.0` from the rebuilt `ghcr.io/drewburr-labs/plex:latest` (`sha256:4f2a2dbb…`) and re-ran `nm -D --defined-only`. Result identical to 2026-08-06: all 19 symbols the shim still supplies remain unexported, including the C23 `__isoc23_*` family. **Shim still required.** Only `libgcompat` was audited; after the pod picks up the new image, run the `nm -D --undefined` diff against the live `iHD_drv_video.so` per Operational notes.

### 2026-08-06 — `plexinc/pms-docker:latest` (PMS 1.43.3.10861-07dfddaeb, image digest `sha256:5bc1d13f…`)

Re-ran the `nm -D --defined-only` check against the new base's `libgcompat.so.0`. Result identical to 2026-06-20: the same 15 FORTIFY/`secure_getenv` symbols are exported; everything else is still missing, including the entire C23 `__isoc23_*` family that causes the load-time relocation failure. The upstream forum thread (938129) auto-closed 2026-07-18 with zero replies. **Shim still required.**

Still missing (unchanged): `__isoc23_strtoul`, `__isoc23_strtol`, `__isoc23_strtoll`, `__isoc23_strtoull`, `__isoc23_fscanf`, `__isoc23_sscanf`, `__wmemcpy_chk`, `__wmemset_chk`, `__mbsnrtowcs_chk`, `__mbsrtowcs_chk`, `__openat_2`, `__openat64_2`, `arc4random`, `arc4random_buf`, `arc4random_uniform`, `getentropy`, `strfromf128`, `strtof128`, `_dl_find_object`

As before, this audits `libgcompat` only. The 1.43.3 transcoder may download a newer iHD driver at runtime — after deploying the rebuilt image, run the `nm -D --undefined` diff from Operational notes against the live driver to catch any new unresolved symbol.

### 2026-06-20 — `plexinc/pms-docker:latest` (PMS binary 2026-05-02, image digest `sha256:c37106c5…`)

Re-ran the symbol check against the new base's bundled `libgcompat.so.0` (extract the `.so` and `nm -D --defined-only`). Upstream has rebuilt `libgcompat` against a newer glibc and now exports **15 of the 34** symbols the shim provides — but the **C23 `__isoc23_*` family is still missing**, which is the exact class that triggers the load-time relocation failure (`__isoc23_strtoul: symbol not found` → VAAPI init fails). **Shim still required; do not drop the patch.**

Now exported by `libgcompat` (shim is redundant for these, but harmless):
`__memcpy_chk`, `__memset_chk`, `__strcpy_chk`, `__snprintf_chk`, `__vsnprintf_chk`, `__vasprintf_chk`, `__printf_chk`, `__fprintf_chk`, `__sprintf_chk`, `__realpath_chk`, `__read_chk`, `__memmove_chk`, `__open_2`, `__open64_2`, `secure_getenv`

Still missing — the shim continues to supply these:
- C23 wrappers: `__isoc23_strtoul`, `__isoc23_strtol`, `__isoc23_strtoll`, `__isoc23_strtoull`, `__isoc23_fscanf`, `__isoc23_sscanf`
- Wide/multibyte FORTIFY: `__wmemcpy_chk`, `__wmemset_chk`, `__mbsnrtowcs_chk`, `__mbsrtowcs_chk`
- `__openat_2`, `__openat64_2`
- Recent libc additions: `arc4random`, `arc4random_buf`, `arc4random_uniform`, `getentropy`
- `_Float128` numerics: `strfromf128`, `strtof128`
- Dynamic loader API: `_dl_find_object`

Note: this audit checks `libgcompat` only. It confirms upstream hasn't fixed the shim out of existence, which is enough to justify keeping the patch. It does **not** re-enumerate the live driver's undefined refs — if a future base bump pulls in a newer `iHD_drv_video.so` / `libstdc++.so.6`, still run the `nm -D --undefined` diff described under Operational notes to catch any *new* unresolved symbol.

## Risks / maintenance

- Brittle: any Plex rebuild that pulls in a newer `libstdc++` or iHD may introduce new unresolved symbols.
- FORTIFY bypass is acceptable here but not stealthy — if Plex ever relies on `__memcpy_chk` for intentional runtime bounds enforcement, those checks become no-ops.
- AppArmor Unconfined is a security posture downgrade from the default profile. The plex container already runs with broad device access (`/dev/dri/*`, large storage mounts) so the marginal risk is small in this environment, but it should be noted for anyone copying this setup into a more security-sensitive context.
