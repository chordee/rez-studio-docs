# Maya Wrapper Package Cross-Platform Implementation Guide

This document provides the standard cross-platform Wrapper `package.py` implementation for Autodesk Maya supporting Windows/Linux artist workstations and render farm nodes, including `MAYA_APP_DIR` farm preference isolation.

---

## 1. Repository Locations

Stored in the central network repository:

- `X:/rez-system/packages/maya/2024/package.py` (Linux: `/mnt/x/rez-system/packages/maya/2024/package.py`)
- `X:/rez-system/packages/maya/2027/package.py` (Linux: `/mnt/x/rez-system/packages/maya/2027/package.py`)

The full example below shows `2024`; `2027` uses the identical file with `version = "2027"`, as the installation path is constructed dynamically from `this.version`.

---

## 2. Complete `package.py`

```python
# -*- coding: utf-8 -*-
name = "maya"

version = "2024"

description = "Autodesk Maya DCC Wrapper Package (Default Installation)"

authors = ["Studio Pipeline Team"]

# Wrappers are pointers only and must never be copied into the local package cache
cachable = False

tools = [
    "maya",
    "mayapy",
    "mayabatch",
    "Render"
]

def commands():
    import os

    # Resolve package version string (e.g. "2024")
    ver_str = str(this.version)

    # 1. Resolve official default install path by OS
    if system.platform == "windows":
        maya_root = f"C:/Program Files/Autodesk/Maya{ver_str}"
    elif system.platform == "linux":
        maya_root = f"/usr/autodesk/maya{ver_str}"
    else:
        stop(f"Unsupported OS platform: {system.platform}")

    # 2. Fail fast if the local installation does not exist
    if not os.path.exists(maya_root):
        stop(
            f"[Rez Wrapper] Autodesk Maya installation directory not found!\n"
            f"Expected path: {maya_root}\n"
            f"Verify that Maya is installed at the official default location on this host."
        )

    # 3. Core environment configuration
    env.MAYA_LOCATION = maya_root

    # Prepend Maya binaries (includes maya, mayapy, Render, and Windows mayabatch.exe)
    env.PATH.prepend(f"{maya_root}/bin")

    # 4. Conditional farm isolation: redirect MAYA_APP_DIR and MAYA_ENV_DIR on farm nodes only
    # - Artist workstations: keep defaults (Windows: ~/Documents/maya; Linux: ~/maya) to preserve user prefs & shelves
    # - Render farm nodes: point to a pre-created, Worker-writable directory (see 02 Section 2)
    #   so user Maya.env, modules/, scripts/, and plug-ins/ are never pulled into farm renders
    if defined("STUDIO_FARM_NODE") and getenv("STUDIO_FARM_NODE") == "1":
        prefs_root = "/var/cache/farm-prefs" if system.platform == "linux" else "C:/farm-prefs"
        maya_app_dir = f"{prefs_root}/maya"
        if not os.path.isdir(maya_app_dir):
            stop(
                f"[Rez Wrapper] Maya farm preference directory not found!\n"
                f"Expected path: {maya_app_dir}\n"
                f"Pre-create the directory and grant Worker write access per deployment rules (see 02 Section 2)."
            )
        env.MAYA_APP_DIR = maya_app_dir
        env.MAYA_ENV_DIR = maya_app_dir
```

---

## 3. Environment Variables & Architecture Notes

1. **Authoritative `MAYA_LOCATION`**:
   Autodesk utilities, the `Render` CLI, and `mayapy` all rely on `MAYA_LOCATION`. `mayapy` resolves its embedded Python environment automatically—**never add Maya's internal Python folder to global `PYTHONPATH`**.
2. **`Render` CLI support**:
   `Render` is the standard headless rendering entrypoint invoked by Deadline and other queue managers. Prepending `{maya_root}/bin` to `PATH` makes `Render` immediately available on restored farm contexts.
3. **`mayabatch` vs Linux invocation**:
   On Windows, `mayabatch.exe` lives directly in `{maya_root}/bin` and works via `PATH` without any `alias()` (avoiding Windows `cmd` `doskey` failures in batch scripts). On Linux, batch mode is invoked via `maya -batch`.
4. **Omit Linux `LD_LIBRARY_PATH` and empty-string initializers**:
   - Maya uses its own embedded `RPATH`; do not prepend `LD_LIBRARY_PATH` globally.
   - Variables such as `MAYA_MODULE_PATH` do not need empty-string initialization in the Maya Wrapper; plugins (such as Maya-USD) create them cleanly on first `append()`/`prepend()`.
5. **Maya farm preference and `Maya.env` isolation**:
   When and only when `STUDIO_FARM_NODE=1`, both `MAYA_APP_DIR` and `MAYA_ENV_DIR` are pointed to `C:/farm-prefs/maya` or `/var/cache/farm-prefs/maya`. Per [Autodesk's Maya.env search order](https://help.autodesk.com/cloudhelp/2024/ENU/Maya-EnvVar/files/GUID-8EFB1AC1-ED7D-4099-9EEE-624097872C04.htm), Maya checks `MAYA_ENV_DIR` before `MAYA_APP_DIR`; setting only `MAYA_APP_DIR` could leave a parent process's `MAYA_ENV_DIR` active and load personal settings. This example shares `maya/Maya.env` across Maya versions on the same host.
   - **Pre-creation during deployment**: Tested only on Windows with Maya 2027 `mayapy` (where Maya auto-created `MAYA_APP_DIR` when the parent directory was writable; Linux, GUI, and `Render` have not been tested yet). To enforce strict deployment-time permissions, [02 Section 2](02-client-and-render-farm-deployment.md) pre-creates `maya/` with Worker ACLs, and `commands()` fails fast via `stop()` if missing.
   - **Boundaries and limits**: `MAYA_APP_DIR` isolates user-level home paths only—it does **not** remove system-wide shared modules (`Common Files/.../mayausd.mod` must still be removed/disabled per [03](03-dcc-wrapper-spec-and-default-paths.md) and [10](10-maya-usd-plugin-package.md)). Concurrent tasks on the same node share this directory; per-task isolation is up to the dispatcher. Windows/Linux farm behavior awaits field verification.
   - **Switching back to workstation**: The Wrapper does not clear inherited `MAYA_APP_DIR` or `MAYA_ENV_DIR`. If a launcher, nested context, or Python API call reuses a farm-mode environment with `STUDIO_FARM_NODE` unset or `0`, Maya keeps using the farm directories. Start workstation sessions from a clean environment, not from a farm-mode shell.

---

## 4. Verification Commands

### 1. Standalone `mayapy` Verification
Run in a terminal:

```bash
rez-env maya==2024 -- mayapy -c "import maya.standalone; maya.standalone.initialize(); import maya.cmds as cmds; print('Maya Version:', cmds.about(v=True))"
```

Expected output:
```text
Maya Version: 2024
```

Verify the second version the same way:

```bash
rez-env maya==2027 -- mayapy -c "import maya.standalone; maya.standalone.initialize(); import maya.cmds as cmds; print('Maya Version:', cmds.about(v=True))"
```

Expected output:
```text
Maya Version: 2027
```

### 2. Farm Render CLI Verification
Verify `Render` resolves correctly:

```bash
rez-env maya==2024 -- Render -help
```
