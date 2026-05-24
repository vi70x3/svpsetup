# SVP + VapourSynth + mpv on Arch Linux — Complete Setup & Fix Guide

> **System:** CachyOS (Arch-based), Kernel 7.0.9, x86_64
> **Hardware:** Intel i5-3570K, NVIDIA GTX 1060 3GB
> **Software:** VapourSynth R77 (source), mpv v0.41.0 (source), SVP 4.7.305, Python 3.14.5, GCC 16.1.1, meson 1.11.1, ninja 1.13.2

---

## Table of Contents

1. [Build & Install VapourSynth from Source](#1-build--install-vapoursynth-from-source)
2. [Fix Missing Shared Libraries for mpv](#2-fix-missing-shared-libraries-for-mpv)
3. [Rebuild mpv with VapourSynth Support](#3-rebuild-mpv-with-vapoursynth-support)
4. [Configure VSScript to Find Python](#4-configure-vsscript-to-find-python)
5. [Fix SVP's `base.py` Template (Linux Bug)](#5-fix-svps-basepy-template-linux-bug)
6. [Set `VSSCRIPT_PATH` Environment Variable System-Wide](#6-set-vsscript_path-environment-variable-system-wide)
7. [Verify Everything Works](#7-verify-everything-works)
8. [File Reference](#8-file-reference)

---

## 1. Build & Install VapourSynth from Source

The AUR package may fail. Build from GitHub instead.

```bash
cd ~/Desktop
git clone https://github.com/vapoursynth/vapoursynth.git
cd vapoursynth
meson setup builddir --prefix=/usr --buildtype=release
ninja -C builddir
sudo ninja -C builddir install
```

**Installs to:** `/usr/lib/python3.14/site-packages/vapoursynth/`

### Post-install: Set up library path, pkg-config, and symlinks

```bash
# Add library path for ldconfig
echo "/usr/lib/python3.14/site-packages/vapoursynth" | sudo tee /etc/ld.so.conf.d/vapoursynth.conf
sudo ldconfig

# Copy pkg-config file
sudo cp builddir/meson-private/vapoursynth.pc /usr/lib/pkgconfig/vapoursynth.pc

# Symlink vspipe to PATH
sudo ln -sf /usr/lib/python3.14/site-packages/vapoursynth/vspipe /usr/bin/vspipe

# Create symlink chain for SVP compatibility (SVP looks for libvapoursynth-script.so.0)
sudo ln -sf /usr/lib/python3.14/site-packages/vapoursynth/libvsscript.so /usr/lib/libvapoursynth-script.so.0
# Note: /usr/lib/libvsscript.so -> libvapoursynth-script.so.0 may already exist from a previous install
```

---

## 2. Fix Missing Shared Libraries for mpv

If mpv fails with missing libraries:

```bash
# Install missing dependencies
sudo pacman -S mujs lua52 libsixel libxpresent
```

---

## 3. Rebuild mpv with VapourSynth Support

The pre-installed mpv may lack VapourSynth support. Rebuild from source:

```bash
cd ~/Desktop
git clone https://github.com/mpv-player/mpv.git
cd mpv
meson setup builddir --prefix=/usr/local -Dvapoursynth=enabled
```

If the build fails with `VSScript4.h: No such file or directory`, add the include path:

```bash
meson configure builddir -Dc_args="-I/usr/lib/python3.14/site-packages/vapoursynth/include"
ninja -C builddir
sudo ninja -C builddir install
```

---

## 4. Configure VSScript to Find Python

VSScript needs to know the Python executable and library paths. It reads this from a TOML config file.

```bash
# Generate the config
python3 -m vapoursynth config
```

This creates `~/.config/vapoursynth/vapoursynth.toml`:

```toml
"/usr/lib/python3.14/site-packages/vapoursynth/libvsscript.so" = ["/usr/bin/python3","/usr/lib/libpython3.14.so.1.0"]
```

**How it works:** VSScript uses `dladdr()` to find the real path of the loaded library, then looks up that path as a key in the TOML file to get `[python_executable, libpython_path]`.

---

## 5. Fix SVP's `base.py` Template (Linux Bug)

**This is the critical fix.** SVP's `/opt/svp/script/base.py` has a bug on Linux where the JScript template markers (`#RESIZE-CODE`, `#RESIZE-BACK`, `#FORCE-CFR`) are replaced via simple string substitution, but the surrounding lines have incorrect indentation, causing Python `IndentationError`.

### Original broken `base.py` (lines 23-28):

```python
#RESIZE-BACK
core.svp2.SmoothFps_RIFE(smooth,smoothfps_params,src=input_um,multi=rife_num/rife_den,fps=src_fps) #FORCE-CFR
    if demo_mode==1:
        return demo(input_m,smooth)
    else:
        return smooth
```

### Fixed `base.py` (lines 23-29):

```python
#RESIZE-BACK
    if rife:
        core.svp2.SmoothFps_RIFE(smooth,smoothfps_params,src=input_um,multi=rife_num/rife_den,fps=src_fps) #FORCE-CFR
    if demo_mode==1:
        return demo(input_m,smooth)
    else:
        return smooth
```

**Two changes:**
1. Added 4-space indentation to `#RESIZE-BACK`, the `SmoothFps_RIFE` line, and the `if demo_mode:` block
2. Wrapped the `SmoothFps_RIFE` line in `if rife:` guard — this line references `rife_num`/`rife_den` which are only defined when `rife=1`

**Apply the fix:**

```bash
sudo python3 -c "
with open('/opt/svp/script/base.py', 'r') as f:
    lines = f.readlines()
for i in [23, 24, 25]:  # 0-indexed: lines 24, 25, 26
    if not lines[i].startswith('    '):
        lines[i] = '    ' + lines[i]
with open('/opt/svp/script/base.py', 'w') as f:
    f.writelines(lines)
"

# Then wrap SmoothFps_RIFE in if rife: guard
sudo python3 -c "
with open('/opt/svp/script/base.py', 'r') as f:
    content = f.read()
old = '    core.svp2.SmoothFps_RIFE(smooth,smoothfps_params,src=input_um,multi=rife_num/rife_den,fps=src_fps) #FORCE-CFR'
new = '    if rife:\n        core.svp2.SmoothFps_RIFE(smooth,smoothfps_params,src=input_um,multi=rife_num/rife_den,fps=src_fps) #FORCE-CFR'
content = content.replace(old, new)
with open('/opt/svp/script/base.py', 'w') as f:
    f.write(content)
"
```

---

## 6. Set `VSSCRIPT_PATH` Environment Variable System-Wide

mpv's VSScript loader checks `getenv("VSSCRIPT_PATH")` first. If not set, it falls back to `dlopen("libvsscript.so")` which resolves through symlinks. Setting it explicitly is the most reliable approach.

**The env var must be set in multiple places** because different processes get their environment from different sources:

```bash
# For systemd user session / desktop environment (most important!)
mkdir -p ~/.config/environment.d
echo 'VSSCRIPT_PATH=/usr/lib/python3.14/site-packages/vapoursynth/libvsscript.so' > ~/.config/environment.d/vapoursynth.conf

# For terminal / bash shells
echo 'export VSSCRIPT_PATH=/usr/lib/python3.14/site-packages/vapoursynth/libvsscript.so' >> ~/.bashrc

# For login shells (PAM)
echo 'VSSCRIPT_PATH=/usr/lib/python3.14/site-packages/vapoursynth/libvsscript.so' | sudo tee -a /etc/environment

# For profile.d
echo 'export VSSCRIPT_PATH=/usr/lib/python3.14/site-packages/vapoursynth/libvsscript.so' | sudo tee /etc/profile.d/vapoursynth.sh
```

**Important:** `/etc/environment` and `/etc/profile.d/` are only read by login shells. The `~/.config/environment.d/` file is read by systemd user sessions and is the most reliable way to set env vars for GUI applications like SVPManager.

**After setting up, log out and back in (or reboot) for all changes to take effect.**

---

## 7. Verify Everything Works

### Test VapourSynth + mpv directly:

```bash
export VSSCRIPT_PATH=/usr/lib/python3.14/site-packages/vapoursynth/libvsscript.so

# Create a minimal test script
cat > /tmp/test_vs.py << 'EOF'
import vapoursynth as vs
core = vs.core
video_in.set_output()
EOF

mpv ~/path/to/video.mp4 --vf=vapoursynth=/tmp/test_vs.py
```

### Test full SVP pipeline:

```bash
export VSSCRIPT_PATH=/usr/lib/python3.14/site-packages/vapoursynth/libvsscript.so
mpv ~/path/to/video.mp4 --input-ipc-server=/tmp/mpvsocket
# Then launch SVPManager and play through the GUI
SVPManager ~/path/to/video.mp4
```

### Expected output when working:
- No `[vapoursynth] Failed to initialize VapourSynth VSScript library` error
- No `IndentationError` from SVP scripts
- Video plays with motion interpolation active

---

## 8. File Reference

| File | Purpose |
|------|---------|
| `/usr/lib/python3.14/site-packages/vapoursynth/` | VapourSynth Python package (built from source) |
| `/usr/lib/python3.14/site-packages/vapoursynth/libvsscript.so` | VSScript shared library |
| `/usr/lib/libvsscript.so` → `libvapoursynth-script.so.0` | Symlink for standard library lookup |
| `/usr/lib/libvapoursynth-script.so.0` → `.../libvsscript.so` | Symlink for SVP compatibility |
| `/usr/bin/vspipe` → `.../vspipe` | Symlink for vspipe in PATH |
| `/etc/ld.so.conf.d/vapoursynth.conf` | Adds VS libs to ldconfig search path |
| `/usr/lib/pkgconfig/vapoursynth.pc` | pkg-config file for building against VS |
| `~/.config/vapoursynth/vapoursynth.toml` | VSScript Python path config |
| `~/.config/environment.d/vapoursynth.conf` | Systemd user session env var |
| `/etc/profile.d/vapoursynth.sh` | Login shell env var |
| `/etc/environment` | PAM/system-wide env var |
| `~/.bashrc` | Bash shell env var |
| `/opt/svp/script/base.py` | SVP's VapourSynth script template (**patched**) |
| `/opt/svp/plugins/libsvpflow1.so` | SVPflow motion estimation plugin |
| `/opt/svp/plugins/libsvpflow2.so` | SVPflow motion interpolation plugin |
| `/opt/svp/plugins/libvapoursynth_plugin.so.30` | SVP VapourSynth integration plugin |
| `/usr/local/bin/mpv` | mpv binary (rebuilt with VapourSynth support) |

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `Python executable and library path couldn't be determined` | `VSSCRIPT_PATH` not set or TOML config missing | Set `VSSCRIPT_PATH` env var; run `python3 -m vapoursynth config` |
| `IndentationError: unexpected indent` in SVP script | `base.py` template has wrong indentation | Apply the `base.py` fix from Section 5 |
| `name 'rife_num' is not defined` | `SmoothFps_RIFE` line executes when `rife=0` | Add `if rife:` guard in `base.py` |
| `libvapoursynth-script.so.0 => not found` | Missing symlink for SVP compatibility | Create symlink chain in `/usr/lib/` |
| `VSScript4.h: No such file` during mpv build | VapourSynth headers in non-standard location | Add `-Dc_args="-I/usr/lib/python3.14/site-packages/vapoursynth/include"` |
| `libmujs.so: cannot open shared object` | Missing mpv dependency | `sudo pacman -S mujs lua52 libsixel libxpresent` |
