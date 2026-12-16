# Houdini Wrapper Package Cross-Platform Implementation Guide

This document provides the standard cross-platform Wrapper `package.py` implementation for SideFX Houdini supporting Windows/Linux artist workstations and render farm nodes, including production farm preference isolation.

---

## 1. Repository Locations

Stored in the central network repository:

- `X:/rez-system/packages/houdini/20.5.278/package.py` (Linux: `/mnt/x/rez-system/packages/houdini/20.5.278/package.py`)
- `X:/rez-system/packages/houdini/22.0.368/package.py` (Linux: `/mnt/x/rez-system/packages/houdini/22.0.368/package.py`)

The full example below shows `20.5.278`; `22.0.368` uses the identical file with `version = "22.0.368"`, as the installation path is constructed dynamically from `this.version`.

---

## 2. Complete `package.py`

```python
# -*- coding: utf-8 -*-
name = "houdini"

version = "20.5.278"

description = "SideFX Houdini DCC Wrapper Package (Default Installation)"

authors = ["Studio Pipeline Team"]

# Wrappers are pointers only and must never be copied into the local package cache
cachable = False

tools = [
    "houdini",
    "houdinifx",
    "hython",
    "hbatch",
    "hscript",
    "ginfo",
    "gconvert",
    "hrender"
]

def commands():
    import os

    # Resolve package version string
    ver_str = str(this.version)

    # 1. Resolve official default install path by OS
    if system.platform == "windows":
        hfs_root = f"C:/Program Files/Side Effects Software/Houdini {ver_str}"
    elif system.platform == "linux":
        hfs_root = f"/opt/hfs{ver_str}"
    else:
        stop(f"Unsupported OS platform: {system.platform}")

    # 2. Fail fast if the local installation does not exist
    if not os.path.exists(hfs_root):
        stop(
            f"[Rez Wrapper] Houdini installation directory not found!\n"
            f"Expected path: {hfs_root}\n"
            f"Verify that Houdini is installed at the official default location on this host."
        )

    # 3. Core environment configuration
    env.HFS = hfs_root
    env.HB = f"{hfs_root}/bin"

    # Prepend Houdini binaries to PATH
    env.PATH.prepend(f"{hfs_root}/bin")

    # 4. Initialize HOUDINI_PATH anchor unconditionally to "&"
    # Note: NEVER guard this with `if not defined()`, otherwise a pre-existing
    # parent variable skips this assignment and a downstream plugin prepend
    # overwrites the trailing "&", dropping built-in Houdini paths.
    env.HOUDINI_PATH = "&"

    # 5. Strict production isolation
    # (A) Prevent loading the user's local houdini.env file
    env.HOUDINI_NO_ENV_FILE = 1

    # (B) Conditional farm isolation: redirect HOUDINI_USER_PREF_DIR on farm nodes only.
    # Note: HOUDINI_PACKAGE_DIR only appends paths; Houdini still scans $HOUDINI_USER_PREF_DIR/packages.
    # Enable farm isolation only when STUDIO_FARM_NODE equals "1":
    # - Artist workstations: keep default home directory (preserves Desktop, Shelves, Hotkeys, etc.)
    # - Render farm nodes: redirect to a deployment-created, Worker-writable directory (see 02 Section 2)
    #   so local ~/houdiniX.X/packages are never pulled into farm renders
    if defined("STUDIO_FARM_NODE") and getenv("STUDIO_FARM_NODE") == "1":
        prefs_root = "/var/cache/farm-prefs" if system.platform == "linux" else "C:/farm-prefs"
        env.HOUDINI_USER_PREF_DIR = f"{prefs_root}/houdini/__HVER__"
```

---

## 3. Environment Variables & Architecture Notes

1. **`HFS` anchor variable**:
   Houdini's internal tools, PySide bindings, and HOM (Houdini Object Model) all depend on `HFS`. Once `HFS` and `PATH` are configured, `hython` resolves its own embedded Python modules automatically—**never force Houdini's embedded `site-packages` into global `PYTHONPATH`**.
2. **Unconditional `HOUDINI_PATH = "&"` initialization**:
   The trailing `&` retains Houdini's factory paths. Downstream plugins (such as Arnold HtoA) execute `env.HOUDINI_PATH.prepend("{root}")`, producing `<htoa_root>;&`.
3. **Conditional `HOUDINI_USER_PREF_DIR` farm isolation**:
   In SideFX's specification, `HOUDINI_PACKAGE_DIR` only adds extra search paths and does not stop Houdini from scanning `~/houdini20.5/packages/*.json`.
   Overriding `HOUDINI_USER_PREF_DIR` unconditionally would wipe artists' personal shelves and hotkeys on workstations and cause multi-user directory collisions on Windows.
   Checking `defined()` first and verifying `getenv()` equals `"1"` isolates farm hosts cleanly:
   - **Artist workstations**: Keep the default user home path so personal workflows remain intact.
   - **Render farm (Worker)**: When `STUDIO_FARM_NODE=1` is set in the farm environment, preferences are redirected to `/var/cache/farm-prefs/houdini/__HVER__` or `C:/farm-prefs/houdini/__HVER__`, preventing `&` from picking up local test packages.
     - **Deployment creates and hardens the parent directory**: Windows `setup_client.ps1 -FarmNode` creates `C:\farm-prefs` and Linux systemd `CacheDirectory=` or `systemd-tmpfiles` creates `/var/cache/farm-prefs`, writable only by `SYSTEM`/`root`, administrators, and the Worker identity (see [02 Section 2](02-client-and-render-farm-deployment.md)). Never use shared locations such as `C:\temp` or `/var/tmp` where any user can pre-populate files.
     - **Version subdirectory**: Whether `houdini/__HVER__` is auto-created by Houdini on first launch has not yet been confirmed on all farm targets (verified on Windows Houdini 21.0; if a target build does not create it, pre-create e.g. `houdini/20.5` during deployment).
     - **Scope limit**: Concurrent tasks of the same Houdini version on the same node share this directory; per-task isolation must be handled by the dispatcher if required.
   - **Switching back to workstation**: The Wrapper does not clear an inherited `HOUDINI_USER_PREF_DIR`. If a launcher, nested context, or Python API call reuses a farm-mode environment with `STUDIO_FARM_NODE` unset or `0`, Houdini keeps using the farm directory. Start workstation sessions from a clean environment, not from a farm-mode shell.
4. **Omit `dsolib` and `LD_LIBRARY_PATH`**:
   - Windows `custom/houdini/dsolib` contains HDK static `.lib` files for C++ compilation, not runtime DLLs.
   - Linux Houdini binaries embed ELF `RPATH` and must not have `LD_LIBRARY_PATH` prepended globally.

---

## 4. Verification Commands

### 1. Headless CLI Verification (`hython`)
Run on Windows or Linux workstations and farm nodes:

```bash
rez-env houdini==20.5.278 -- hython -c "import hou; print('Houdini Version:', hou.applicationVersionString())"
```

Expected output:
```text
Houdini Version: 20.5.278
```

Verify the second version the same way:

```bash
rez-env houdini==22.0.368 -- hython -c "import hou; print('Houdini Version:', hou.applicationVersionString())"
```

Expected output:
```text
Houdini Version: 22.0.368
```

### 2. Farm Render Command Verification (Karma Render Test)
```bash
rez-env houdini==20.5.278 -- hrender -e -f 1 10 -d karma1 /mnt/x/jobs/shot010/fx.hip
```
