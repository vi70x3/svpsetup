# SVP + VapourSynth + mpv on Arch Linux

Complete setup guide and fixes for running [SmoothVideo Project](https://www.svp-team.com/) (SVP) with VapourSynth and mpv on Arch-based Linux distributions (CachyOS, Arch, Manjaro, etc.).

## Quick Start

Read [`MEMORY.md`](./MEMORY.md) for the full step-by-step guide.

## Files

| File | Description |
|------|-------------|
| [`MEMORY.md`](./MEMORY.md) | Complete setup guide with all fixes |
| `base.py.fixed` | Fixed SVP `base.py` template (apply to `/opt/svp/script/base.py`) |
| `base.py.original` | Original broken `base.py` for reference |

## Key Fixes

1. **Build VapourSynth from source** — AUR package may fail
2. **Rebuild mpv with `-Dvapoursynth=enabled`** — pre-built mpv lacks VS support
3. **Fix SVP's `base.py` template** — indentation bug on Linux causes `IndentationError`
4. **Set `VSSCRIPT_PATH` env var** — VSScript can't find Python without it on Linux

## System Tested On

- **OS:** CachyOS Linux (Arch-based, rolling)
- **Kernel:** 7.0.9
- **CPU:** Intel i5-3570K
- **GPU:** NVIDIA GTX 1060 3GB
- **VapourSynth:** R77 (built from source)
- **mpv:** v0.41.0 (built from source with VapourSynth)
- **SVP:** 4.7.305
- **Python:** 3.14.5
