# sample-cache

A local caching system for music production sample libraries. Stores samples permanently on a Raspberry Pi NAS and syncs active project libraries to the MacBook Pro's internal SSD for full-speed DAW playback, retaining hot libraries within a configurable disk-budget watermark (LRU eviction) with optional explicit manual purge.

## The Problem

Large sample libraries (orchestral, synth, drums) need fast random I/O for real-time streaming in a DAW. The options and their limitations:

| Storage Method | Sequential Read | Random 4K Read | Verdict |
|---|---|---|---|
| Internal NVMe SSD | ~3,000-7,000 MB/s | ~500-1,000 MB/s | Perfect, but limited capacity |
| External Thunderbolt 4/5 NVMe SSD | ~3,000+ MB/s | ~400-800 MB/s | Fast & portable, but extra hardware to carry/plug in and needs separate NAS backup |
| SD card (UHS-II via MacBook slot) | ~200 MB/s | ~5-20 MB/s | Too slow for heavy sample streaming |
| USB-C flash drive | ~150-1,000 MB/s | ~5-30 MB/s | Same random I/O problem |
| Gigabit NAS (direct streaming) | ~110 MB/s | Limited by network | Risky for real-time playback |
| **Cached from NAS to internal SSD** | **~3,000-7,000 MB/s** | **~500-1,000 MB/s** | **Best of both worlds** |

### Why Random I/O Matters

Sample libraries don't read files sequentially. When you play a chord with velocity layers and round-robins, the sampler makes dozens of small random reads simultaneously. SD cards and flash drives have 50-100x worse random read performance than NVMe SSDs. Sequential speed benchmarks are misleading for this use case.

### MacBook Pro M4 Pro SD Slot

- UHS-II only (not UHS-III), capped at ~250 MB/s by Apple
- Best available card: SanDisk Extreme PRO 1TB (~200 MB/s read, ~90 MB/s write)
- Fine for file transfers and camera cards, not for real-time sample streaming under heavy polyphony

## The Solution: Size-Capped Local NVMe Cache

```
Pi NAS (NVMe storage, permanent read-only source of truth)
         |
    rsync 3.x delta sync (~110 MB/s over Gigabit, or via WireGuard remotely)
         v
Internal SSD cache folder (persistent, size-capped, read-only sample files)
         |
    DAW streams samples at 3,000+ MB/s
         |
    cache exceeds disk budget -> LRU eviction of stale libraries (or explicit manual purge)
```

### Cache Lifecycle & How It Works

Instead of unconditionally deleting the cache after every session (which would force a full re-download the next day and defeat delta syncs), the cache uses **persistent LRU retention with a disk-budget watermark** plus an **explicit manual purge** command:

1. **Samples live permanently on the Pi NAS** — cheap, expandable, read-only source of truth
2. **Before a session**, `sync.sh` syncs only the libraries listed in the project manifest to the local cache directory on the internal SSD
3. **The DAW points to the cache directory** — playback runs at full internal SSD speed
4. **Across sessions, hot libraries stay cached** — as long as total cache usage stays below `max_size_gb`, libraries remain on disk so subsequent daily `rsync` runs only transfer deltas and finish in seconds
5. **When the disk budget is exceeded (or when you explicitly run a manual purge)**, `cleanup.sh` evicts least-recently-used libraries down to `low_watermark_gb` (or purges specified libraries on demand) after passing safety checks
6. **Originals never leave the Pi** — the Mac only pulls read-only copies; user-created patches, bounces, and presets live in a separate writable folder outside the cache

### Sync Times (Gigabit Ethernet)

| Library Size | First Sync (or after eviction/purge) | Subsequent Syncs (cached, rsync delta) |
|---|---|---|
| 5 GB | ~45 seconds | Seconds (only changed files) |
| 20 GB | ~3 minutes | Seconds |
| 50 GB | ~8 minutes | Seconds |
| 100 GB | ~15 minutes | Seconds |

Because hot libraries remain cached across sessions until evicted by the disk-budget watermark or explicitly purged, daily syncs only check metadata and transfer changed/new files. Evicted or purged libraries require a full transfer the next time they are requested.

## Architecture

### Planned Features

- **Project manifests** — per-project YAML files listing which sample folders are needed; required transfer size is calculated dynamically via `rsync --dry-run --stats` and checked against free disk space (`df`) before copying
- **Resilient `rsync 3.x` sync** — efficient delta transfers via Homebrew GNU `rsync` 3.x with resumable partials (`--partial --partial-dir=.rsync-partial`) and optional post-sync checksum/size verification
- **Size-capped LRU retention & explicit manual purge** — retains active libraries up to `max_size_gb` using a lightweight JSON/SQLite access-timestamp manifest (not APFS `atime`), evicting stale libraries down to `low_watermark_gb` only when over budget or when manually invoked
- **Data-loss & safety guards** — read-only cache enforcement, pre-deletion dirty-file checks against the sync manifest, strict cache-root path assertions with a sentinel file, `lsof`/session-lock checks instead of fragile process polling, and `--dry-run` enabled by default for destructive cleanup commands
- **Hardened remote access** — split-tunnel WireGuard (`AllowedIPs` scoped to NAS only), server-side read-only `rrsync -ro` enforcement, `chmod 600` key permissions, and SSH host-key pinning
- **DAW integration notes** — how to configure Kontakt, Logic, and Ableton to read from the fixed cache path while keeping user edits safely outside it

### Directory Structure (Planned)

```
~/SampleCache/                    # Local cache on internal SSD (read-only sample files)
  .sample-cache-root              # Sentinel marker required before any cleanup/delete
  kontakt/
    spitfire-bbc-so/
    orchestral-tools-berlin/
  ableton/
    packs/
  logic/
    sampler-instruments/

~/Music/SampleUserData/           # Separate writable layer for custom presets/.nki/.asd edits

~/.local/state/sample-cache/      # Local runtime state (outside cache root)
  state.json                      # (or state.db) LRU access timestamps & synced file checksums/mtimes
  sample-cache.lock               # Shared lockfile coordinating sync.sh and cleanup.sh

sample-cache/                     # This repo
  manifests/                      # Per-project sample manifests
    orchestral-template.yaml
    electronic-set.yaml
  scripts/
    sync.sh                       # Main sync script
    cleanup.sh                    # Cache LRU eviction & explicit manual purge script
  config.example.yaml             # Template config (copy to untracked config.yaml)
```

### Config (Planned)

```yaml
# config.yaml (untracked; copy from config.example.yaml)
nas:
  host: 192.168.1.50              # Static Pi NAS LAN IP (preferred over mDNS pi-nas.local)
  user: <username>                # Dedicated read-only SSH user on the Pi (e.g. sample-sync)
  sample_root: /mnt/nvme/samples  # Where samples live on the Pi (enforced read-only via rrsync -ro)

ssh:
  identity_file: ~/.ssh/id_ed25519_sample_cache   # chmod 600
  known_hosts_file: ~/.ssh/sample_cache_known_hosts
  strict_host_key_checking: yes
  identities_only: yes

cache:
  path: ~/SampleCache             # Local cache directory (must contain .sample-cache-root)
  sentinel_file: .sample-cache-root
  state_file: ~/.local/state/sample-cache/state.json  # JSON or SQLite LRU + checksum manifest
  max_size_gb: 100                # High watermark: trigger LRU eviction when exceeded
  low_watermark_gb: 80            # Target size after LRU eviction
  min_free_space_gb: 20           # Abort sync if local free disk space would drop below this margin

safety:
  read_only_cache: true           # chmod -R a-w on synced sample files (or read-only mount)
  dry_run_default: true           # Destructive cleanup commands preview changes unless --apply is passed
  abort_on_dirty_files: true      # Refuse deletion if local checksum/mtime differs or untracked files exist
  check_open_files: true          # Verify via lsof + session lock rather than DAW process-name polling
```

### Manifest (Planned)

```yaml
# manifests/orchestral-template.yaml
name: Orchestral Template
libraries:
  - path: kontakt/spitfire-bbc-so
  - path: kontakt/ot-berlin-strings
  - path: kontakt/cinematic-studio-brass
```

Do not hardcode `size_gb` or `total_gb` in manifests — library sizes drift after vendor updates. Instead, `sync.sh` queries the actual transfer size via `rsync --dry-run --stats` and checks local free space with `df` (including `min_free_space_gb`) before downloading.

## Safety & Data-Loss Prevention

Because sync is strictly one-way (NAS → SSD) and `cleanup.sh` deletes local directories, the scripts enforce a non-negotiable pre-implementation safety contract (`set -euo pipefail` in every script):

### 1. Protecting Unsynced Local DAW Edits (`.nki`, `.nkm`, `.asd`, Presets)

DAWs and samplers frequently write sidecar or modified files inside library directories (Ableton `.asd` warp/analysis files, Kontakt `.nki`/`.nkm` patches modified in-place by Batch Resave, custom user presets, or bounced audio). Deleting a cache folder containing unsynced local writes would cause permanent data loss.

- **Read-only cache / separate write layer:** After syncing, `sync.sh` marks cached sample files read-only (`chmod -R a-w`, or mounts the cache read-only) so DAWs cannot silently save edits into an ephemeral cache. Writable user presets, modified `.nki` patches, and project bounces must live in a separate persistent folder outside `~/SampleCache/` (e.g. `~/Music/SampleUserData/` or inside the DAW project bundle).
- **Pre-deletion dirty-file check:** Before evicting or purging any library, `cleanup.sh` compares local files against the recorded sync manifest (checksum, size, and mtime from the NAS transfer). If any locally modified, newer, or untracked file (such as a `.nki`, `.nkm`, or `.asd` file) is detected, `cleanup.sh` **aborts deletion** and lists the dirty paths unless the user explicitly passes `--force`.

### 2. Strict Path-Prefix & Root-Guard Assertions

Before any `rm -rf` or `rsync --delete` executes:

- Resolve the canonical target path (`realpath`) and verify the configured cache root is **non-empty**, **not `/`**, **not `$HOME`**, and **not an unmounted/missing volume**.
- Verify that every deletion target is strictly nested beneath the resolved cache root prefix (no `..` traversal or symlink escapes).
- Require the sentinel file (`.sample-cache-root`) to exist directly inside the cache root; if missing, abort immediately.

### 3. Safe Defaults (`--dry-run`) & Integrity Checks

- **Dry-run by default:** Destructive cleanup and eviction operations (`cleanup.sh`, `--evict`, `--purge`) default to `--dry-run`, printing candidate libraries and reclaimable bytes without deleting anything. Actual deletion requires an explicit `--apply` flag.
- **Pre-sync disk space check:** Before transferring, `sync.sh` checks estimated transfer size against available SSD space (`df`) and aborts if free space would fall below `min_free_space_gb`.
- **Post-sync integrity verification:** Optional manifest size/checksum verification after remote syncs ensures partial or corrupted transfers are caught before loading a DAW session.

### 4. Session Locks & Open-File (`lsof`) Checks

Polling a hardcoded list of DAW process names (`Logic`, `Ableton`, `Kontakt`) is fragile: it misses audio plugin hosts (`AUHostingService`, Vienna Ensemble Pro, Komplete Kontrol, standalone players) and breaks across macOS sleep/wake cycles.

- **Mutual exclusion lockfile:** `sync.sh` and `cleanup.sh` acquire a shared lockfile (`~/.local/state/sample-cache/sample-cache.lock`) so a cleanup can never race with an active sync or active session.
- **Open-file inspection:** Before evicting or purging a cached library, `cleanup.sh` runs `lsof +D "<library_path>"` and refuses to remove any directory with open file descriptors.

## macOS Platform & `rsync` Implementation Notes

### LRU Tracking Without APFS `atime`

macOS APFS mounts filesystems with deferred/`noatime`/`relatime` semantics and does not reliably update file access timestamps (`atime`) on reads. Relying on `find -atime` to pick least-recently-used sample libraries will misclassify active libraries as stale.

- **Manifest-based LRU tracking:** Maintain a lightweight JSON or SQLite state file (`~/.local/state/sample-cache/state.json` or `state.db`) recording each cached library's `last_used_at` timestamp, byte size, and synced file checksums/mtimes.
- Whenever `sync.sh` activates a project manifest, it updates `last_used_at` for every library in that manifest. `cleanup.sh` uses those explicit timestamps for deterministic LRU eviction.

### Bundled macOS `rsync` vs. Homebrew `rsync` 3.x

macOS ships an outdated GPLv2 `rsync 2.6.9` (or `openrsync` on macOS 15.4+), which lacks or diverges on critical flags compared to GNU `rsync` 3.x:

- `--info=progress2` is unsupported on legacy macOS `rsync 2.6.9`.
- `--partial-dir` behavior, extended attributes (`-X` / `xattrs`), and Unicode normalization (`--iconv`) differ significantly between Apple's bundled binary and Linux GNU `rsync` 3.x on the Pi.

**Prerequisite:** Install GNU `rsync` 3.x via Homebrew (`brew install rsync`) and invoke `/opt/homebrew/bin/rsync` explicitly in `sync.sh`.

**Standardized `rsync` flags:**

```bash
/opt/homebrew/bin/rsync -aH \
  --partial --partial-dir=.rsync-partial \
  --info=progress2 \
  --protect-args \
  -e "ssh -i ~/.ssh/id_ed25519_sample_cache -o StrictHostKeyChecking=yes -o IdentitiesOnly=yes -o UserKnownHostsFile=~/.ssh/sample_cache_known_hosts" \
  "<username>@<nas-host>:kontakt/spitfire-bbc-so/" \
  "$HOME/SampleCache/kontakt/spitfire-bbc-so/"
```

- **Resumable remote transfers:** `--partial --partial-dir=.rsync-partial` allows interrupted multi-hour remote syncs to resume cleanly without leaving half-written sample files at their final paths.
- **No `-z` compression:** Omit `-z` because WAV, NCW, and FLAC audio samples are already compressed or incompressible, so inline compression wastes Pi 5 CPU without meaningful bandwidth savings.
- **Extended attributes (`xattrs`):** Avoid blindly syncing macOS-specific Finder/quarantine xattrs (`-X`) unless explicitly needed and tested across both macOS and Linux ext4/btrfs.

## Hardware Context

### MacBook Pro M4 Pro
- Internal SSD: ~3,000-7,000 MB/s (plenty for any sample workload)
- SD card slot: UHS-II, ~250 MB/s max (not fast enough for heavy sample streaming)
- USB-C/Thunderbolt 5 ports: overkill for flash drives, great for NVMe enclosures

### Raspberry Pi NAS
- Pi 5 with NVMe drive (~700-800 MB/s local read, bottlenecked by Gigabit at ~110 MB/s over network)
- Gigabit Ethernet: ~110 MB/s practical throughput
- Potential upgrade: 2.5GbE USB adapters on both ends (~280 MB/s) for faster initial syncs

### Network Upgrade Options (Future)

| Setup | Throughput | Initial Sync (20 GB) | Direct Streaming? |
|---|---|---|---|
| Gigabit Ethernet (current) | ~110 MB/s | ~3 min | Risky under heavy load |
| 2.5GbE USB adapters | ~280 MB/s | ~1.2 min | Moderate loads OK |
| 10GbE (requires switch + adapters) | ~1,000 MB/s | ~20 sec | Yes, most workloads |

For the local cache approach, Gigabit is perfectly adequate — speed only matters during the initial sync (or after an eviction), not during production.

## Remote Access: Sync From Anywhere

The local cache approach works identically over the internet — not just on the local network. With a split-tunnel WireGuard VPN to the Pi, `rsync` runs the same scripts, routed over the encrypted tunnel.

### WireGuard (Recommended)

- Direct encrypted tunnel between Mac and Pi, minimal overhead
- Built into the Linux kernel — runs natively on Pi with negligible CPU cost
- `rsync` works identically over it — same scripts, same commands
- No middleman, lowest possible latency for a point-to-point connection
- Easy to set up: one config file on each end

### Cloudflare Tunnel (Alternative — Not Recommended for Bulk Sync)

- Routes traffic through Cloudflare's network — adds latency
- Better suited for exposing web services than bulk file transfers
- Free tier has fair-use bandwidth policies that could be a concern for large syncs
- More moving parts for no real benefit in this use case

### Remote Sync Times

The bottleneck when away from home is the Pi's **upload speed** (your home internet upstream):

| Connection | Upload Speed | 20 GB First Sync (or after eviction) | Subsequent rsync (while cached) |
|---|---|---|---|
| Local Gigabit | ~110 MB/s | ~3 min | Seconds |
| FTTP (UK, good) | ~6-12 MB/s | 28-55 min | Seconds |
| FTTC (UK, typical) | ~1.2-2.5 MB/s | 2-4 hours | Seconds |

**Key insight:** Because the cache uses persistent LRU retention rather than purging after every session, hot libraries stay on the internal SSD and day-to-day remote `rsync` runs only transfer deltas (finishing in seconds even over slow connections). Only an uncached or previously evicted library requires a full transfer — and `--partial --partial-dir=.rsync-partial` ensures interrupted transfers resume cleanly.

### Security Hardening (WireGuard + SSH/rsync)

Exposing remote sync to the internet requires strict least-privilege controls so a script bug or stolen laptop can never damage the permanent NAS archive:

1. **Read-Only NAS Enforcement (`rrsync -ro`):** Create a dedicated unprivileged SSH user (`<username>`, e.g. `sample-sync`) on the Pi and restrict its `~/.ssh/authorized_keys` entry using `rrsync -ro` (bundled with `rsync`):
   ```text
   command="/usr/bin/rrsync -ro /mnt/nvme/samples",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-ed25519 AAAA... sample-cache-macbook
   ```
   This prevents interactive shell access and guarantees the MacBook can **only read** from `/mnt/nvme/samples` — even a reversed `rsync --delete` command cannot modify or delete originals on the Pi.

2. **Split-Tunnel WireGuard (`AllowedIPs`):** Scope the MacBook's WireGuard peer configuration strictly to the Pi NAS address or WireGuard subnet — **never** `0.0.0.0/0` unless full-tunnel routing is explicitly desired:
   ```ini
   [Interface]
   PrivateKey = <client-private-key>
   Address = 10.0.0.3/32

   [Peer]
   PublicKey = <pi-public-key>
   PresharedKey = <preshared-key>
   Endpoint = home.example.com:51820
   AllowedIPs = 10.0.0.2/32        # NAS host only (or NAS WireGuard subnet e.g. 10.0.0.0/24)
   PersistentKeepalive = 25
   ```
   On the Pi, configure `ufw`/`nftables` so only UDP `51820` is exposed externally and SSH (`22/tcp`) is reachable only from trusted LAN and `wg0`.

3. **Key & Config File Permissions (`chmod 600`):** Lock down all private keys and WireGuard configs on both machines (`chmod 700 ~/.ssh /etc/wireguard`, `chmod 600 ~/.ssh/id_ed25519_sample_cache /etc/wireguard/wg0.conf`). Never commit real `config.yaml`, `*.key`, or `*.conf` files to git.

4. **SSH Host-Key Pinning:** Always pass `StrictHostKeyChecking=yes`, `IdentitiesOnly=yes`, and a dedicated `UserKnownHostsFile` with the Pi's pinned host key. Connect using a static LAN IP or the WireGuard IP (`10.0.0.2`) rather than trusting mDNS (`pi-nas.local`) on untrusted Wi-Fi networks, mitigating mDNS spoofing and MITM attacks.

### Planned Config (Remote)

```yaml
# config.yaml — remote section
remote:
  method: wireguard
  wireguard:
    interface: wg0
    pi_endpoint: home.example.com:51820
    pi_internal_ip: 10.0.0.2     # Pi's WireGuard address
    allowed_ips: 10.0.0.2/32     # Split-tunnel: route NAS traffic only, not 0.0.0.0/0
```

When connected via WireGuard, `sync.sh` targets `pi_internal_ip` (`10.0.0.2`) with the same pinned SSH host key and `rrsync -ro` identity. Everything else stays the same.

## DAW Integration Notes

### Kontakt
- **Batch Resave caveat:** Kontakt's **Batch Resave** does **not** copy samples to a local folder — it scans a library and **rewrites `.nki`/`.nkm` instrument patch files in-place** with updated absolute/relative sample references. (To actually copy/bundle samples locally, use *Collect Samples / Batch Compress* or *Save Patch + Samples*.)
- **Do not run Batch Resave against `~/SampleCache/`:** Because `~/SampleCache/` is a read-only, evictable mirror of the NAS, in-place `.nki`/`.nkm` rewrites will either fail due to read-only permissions or create unsynced local changes that risk data loss (and will be flagged by `cleanup.sh`'s dirty-file check). If a library needs Batch Resave, perform it once on the canonical NAS copy before syncing, or save custom modified `.nki` patches into `~/Music/SampleUserData/` outside the cache.
- Set library paths to the fixed cache directory (`~/SampleCache/kontakt/...`) in Kontakt's Library Manager.
- Kontakt streams from disk by default; internal SSD cache gives full NVMe random read performance.

### Logic Pro (Sampler/EXS24)
- Configure sample search paths to include the fixed cache directory (`~/SampleCache/logic/...`).
- Keep project-specific edits and bounced audio inside the Logic project package (via *Consolidate*), never inside `~/SampleCache/`.

### Ableton Live
- Add `~/SampleCache/ableton/` to Places in the browser for read-only sample browsing.
- Use *Collect All and Save* to copy project-used samples and edits into the Ableton project folder.
- Note that Ableton can generate `.asd` analysis/warp sidecar files next to audio files; disable *"Create Analysis Files"* if browsing read-only cache directories, or expect `cleanup.sh`'s dirty-file guard to refuse eviction until untracked `.asd` files are reviewed.

### General Approach
- Keep the cache path consistent (e.g. `~/SampleCache/`) so DAW configs never need updating.
- Keep all writable user files (`.nki` edits, presets, `.asd` sidecars, project bounces) outside `~/SampleCache/`.
- Only cached library contents change via LRU eviction or manual purge; the root path stays fixed.

## References

- [MacBook Pro M4 Pro Tech Specs (Apple)](https://support.apple.com/en-us/121553) — SD slot is UHS-II, ~250 MB/s max
- [SD Card Slot UHS-II Speeds (MacRumors)](https://www.macrumors.com/2021/10/21/2021-macbook-pro-sd-card-reader-speed/)
- [SanDisk SD Cards](https://www.sandisk.com/product-portfolio/memory-cards/sd-cards) — Extreme PRO tops at ~200 MB/s read
- [Sample Libraries on 10GbE NAS (VI-Control)](https://vi-control.net/community/threads/sample-libraries-on-10gbe-nas.103867/)
- [Sample Library Storage: NAS or External SSD (VI-Control)](https://vi-control.net/community/threads/sample-libraries-storage-nas-or-external-ssd-what-requirements-for-the-nas.150393/)
- [NVMe Base for Raspberry Pi 5 (Electromaker)](https://www.electromaker.io/blog/article/nvme-base-supercharge-raspberry-pi-5-with-high-speed-storage)

## Status

**Pre-development** — This repo currently contains research, architecture planning, and pre-implementation safety/security specifications. Implementation will follow once the MacBook Pro and Pi NAS are set up.
