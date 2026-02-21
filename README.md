# sample-cache

A local caching system for music production sample libraries. Stores samples permanently on a Raspberry Pi NAS and syncs them to the MacBook Pro's internal SSD for full-speed DAW playback, then cleans up after each session.

## The Problem

Large sample libraries (orchestral, synth, drums) need fast random I/O for real-time streaming in a DAW. The options and their limitations:

| Storage Method | Sequential Read | Random 4K Read | Verdict |
|---|---|---|---|
| Internal NVMe SSD | ~3,000-7,000 MB/s | ~500-1,000 MB/s | Perfect, but limited capacity |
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

## The Solution: Cache-and-Purge

```
Pi NAS (NVMe storage, permanent home for all samples)
         |
    rsync at session start (~110 MB/s over Gigabit)
         v
Internal SSD cache folder (temporary, full NVMe speed)
         |
    DAW streams samples at 3,000+ MB/s
         |
    session ends -> delete cache, reclaim space
```

### How It Works

1. **Samples live permanently on the Pi NAS** — cheap, expandable, safe
2. **Before a session**, a sync script copies only the samples needed for that project to a local cache directory on the internal SSD
3. **The DAW points to the cache directory** — playback is at full internal SSD speed
4. **After the session**, the cache is cleaned up — internal SSD space is reclaimed
5. **Originals never leave the Pi** — the Mac only holds temporary copies

### Sync Times (Gigabit Ethernet)

| Library Size | First Sync | Subsequent Syncs (rsync delta) |
|---|---|---|
| 5 GB | ~45 seconds | Seconds (only changed files) |
| 20 GB | ~3 minutes | Seconds |
| 50 GB | ~8 minutes | Seconds |
| 100 GB | ~15 minutes | Seconds |

After the first sync, rsync only transfers changed/new files, so daily syncs are near-instant.

## Architecture

### Planned Features

- **Project manifests** — per-project config files listing which sample folders are needed
- **rsync-based sync** — efficient delta transfers, only copies what's changed
- **Auto-cleanup** — purge cache when DAW hasn't been active for X hours (via launchd)
- **Size cap with LRU eviction** — if cache exceeds a threshold (e.g. 100 GB), evict least-recently-used libraries first
- **DAW integration notes** — how to configure Kontakt, Logic, Ableton etc. to use the cache path

### Directory Structure (Planned)

```
~/SampleCache/                    # Local cache on internal SSD
  kontakt/
    spitfire-bbc-so/
    orchestral-tools-berlin/
  ableton/
    packs/
  logic/
    sampler-instruments/

sample-cache/                     # This repo
  manifests/                      # Per-project sample manifests
    orchestral-template.yaml
    electronic-set.yaml
  scripts/
    sync.sh                       # Main sync script
    cleanup.sh                    # Cache cleanup script
  config.example.yaml             # User config (Pi address, cache path, limits)
```

### Config (Planned)

```yaml
# config.yaml
nas:
  host: pi-nas.local              # Pi NAS hostname/IP
  user: simon
  sample_root: /mnt/nvme/samples  # Where samples live on the Pi

cache:
  path: ~/SampleCache             # Local cache directory
  max_size_gb: 100                # Auto-evict when exceeded
  cleanup_after_hours: 24         # Delete cache after DAW idle for this long

daw:
  detect: auto                    # Watch for Logic/Ableton/Kontakt process
```

### Manifest (Planned)

```yaml
# manifests/orchestral-template.yaml
name: Orchestral Template
libraries:
  - path: kontakt/spitfire-bbc-so
    size_gb: 25
  - path: kontakt/ot-berlin-strings
    size_gb: 18
  - path: kontakt/cinematic-studio-brass
    size_gb: 8
total_gb: 51
```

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

For the cache approach, Gigabit is perfectly adequate — speed only matters during the initial sync, not during production.

## Remote Access: Sync From Anywhere

The cache-and-purge approach works identically over the internet — not just on the local network. With a VPN tunnel to the Pi, rsync runs the same scripts, just routed remotely.

### WireGuard (Recommended)

- Direct encrypted tunnel between Mac and Pi, minimal overhead
- Built into the Linux kernel — runs natively on Pi with negligible CPU cost
- rsync works identically over it — same scripts, same commands
- No middleman, lowest possible latency for a point-to-point connection
- Easy to set up: one config file on each end

### Cloudflare Tunnel (Alternative)

- Routes traffic through Cloudflare's network — adds latency
- Better suited for exposing web services than bulk file transfers
- Free tier has fair-use bandwidth policies that could be a concern for large syncs
- More moving parts for no real benefit in this use case

### Remote Sync Times

The bottleneck when away from home is the Pi's **upload speed** (your home internet upstream):

| Connection | Upload Speed | 20 GB First Sync | Subsequent rsync |
|---|---|---|---|
| Local Gigabit | ~110 MB/s | ~3 min | Seconds |
| FTTP (UK, good) | ~6-12 MB/s | 28-55 min | Seconds |
| FTTC (UK, typical) | ~1.2-2.5 MB/s | 2-4 hours | Seconds |

**Key insight:** After the first sync, rsync only transfers deltas. Day-to-day remote syncs are near-instant even over slow connections. The initial sync is the only painful one — start it when you open the laptop, and it's done by the time you've set up.

### Planned Config (Remote)

```yaml
# config.yaml — remote section
remote:
  method: wireguard              # wireguard or cloudflare
  wireguard:
    interface: wg0
    pi_endpoint: home.example.com:51820
    pi_internal_ip: 10.0.0.2     # Pi's WireGuard address
```

When connected via WireGuard, the sync script uses the Pi's WireGuard IP instead of the LAN hostname. Everything else stays the same.

## DAW Integration Notes

### Kontakt
- **Batch Resave**: copies all referenced samples to a local folder — can be adapted to work with the cache
- Set library paths to the cache directory in Kontakt's Library Manager
- Kontakt streams from disk by default; internal SSD cache = best performance

### Logic Pro (Sampler/EXS24)
- Sample search paths can be configured to include the cache directory
- "Consolidate" feature copies project samples locally — similar concept

### Ableton Live
- "Collect All and Save" consolidates samples into the project folder
- Can add cache directory to Places in the browser

### General Approach
- Keep the cache path consistent (e.g. `~/SampleCache/`) so DAW configs never need updating
- Only the cache contents change per session; the path stays fixed

## References

- [MacBook Pro M4 Pro Tech Specs (Apple)](https://support.apple.com/en-us/121553) — SD slot is UHS-II, ~250 MB/s max
- [SD Card Slot UHS-II Speeds (MacRumors)](https://www.macrumors.com/2021/10/21/2021-macbook-pro-sd-card-reader-speed/)
- [SanDisk SD Cards](https://www.sandisk.com/product-portfolio/memory-cards/sd-cards) — Extreme PRO tops at ~200 MB/s read
- [Sample Libraries on 10GbE NAS (VI-Control)](https://vi-control.net/community/threads/sample-libraries-on-10gbe-nas.103867/)
- [Sample Library Storage: NAS or External SSD (VI-Control)](https://vi-control.net/community/threads/sample-libraries-storage-nas-or-external-ssd-what-requirements-for-the-nas.150393/)
- [NVMe Base for Raspberry Pi 5 (Electromaker)](https://www.electromaker.io/blog/article/nvme-base-supercharge-raspberry-pi-5-with-high-speed-storage)

## Status

**Pre-development** — This repo currently contains research and architecture planning. Implementation will follow once the MacBook Pro and Pi NAS are set up.
