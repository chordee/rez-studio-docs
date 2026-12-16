# DCC Wrapper Package Specification & Default Install Paths

This document defines the packaging philosophy, default local installation path matrix, and `package.py` authoring standards for commercial Digital Content Creation (DCC) applications (Houdini, Maya, Nuke) under Rez.

---

## 1. Why Use Wrapper Mode for Commercial DCCs?

Rez repositories typically contain two distinct package categories:
1. **Self-contained / Payload Packages**:
   Source files, plugins, and compiled binaries are stored directly inside the central NAS package repository (for example Arnold HtoA and Maya-USD covered later).
2. **Wrapper Packages**:
   The package directory contains **a lightweight `package.py` and, where needed, small launcher scripts** (such as the Nuke shims in [06](06-nuke-wrapper-package.md)), with none of the large application binaries. Its job is to act as a pointer and translator: locate the commercial DCC already installed at the host's default local path and configure its required environment variables.

### Three Decisive Reasons for Wrappers:
* **Storage footprint and network bandwidth**: Maya, Houdini, and Nuke each take 5 GB–20 GB. Storing them on the NAS wastes storage and saturates the network whenever dozens of workstations or farm nodes start concurrently.
* **OS-level runtime dependencies**: Windows installs rely on MSI/registry entries and Visual C++ Redistributables, while Linux installs rely on RPM/system GLIBC and X11 libraries. Local installation avoids missing system shared-library dependencies.
* **Strict version pinning**: Even though applications are installed locally, Rez Wrappers let artists and shows target exact DCC versions cleanly per project.

---

## 2. Default Installation Path Matrix for Core DCCs

In this studio architecture, all workstations and farm nodes strictly use official default installation paths:

| Application | Rez Package Version | Windows Official Default Path | Linux Official Default Path |
| :--- | :--- | :--- | :--- |
| **SideFX Houdini** | 20.5.278 | `C:/Program Files/Side Effects Software/Houdini 20.5.278` | `/opt/hfs20.5.278` |
| **SideFX Houdini** | 22.0.368 | `C:/Program Files/Side Effects Software/Houdini 22.0.368` | `/opt/hfs22.0.368` |
| **Autodesk Maya** | 2024 | `C:/Program Files/Autodesk/Maya2024` | `/usr/autodesk/maya2024` |
| **Autodesk Maya** | 2027 | `C:/Program Files/Autodesk/Maya2027` | `/usr/autodesk/maya2027` |
| **Foundry Nuke** | 15.1.1 (maps to 15.1v1) | `C:/Program Files/Nuke15.1v1` | `/usr/local/Nuke15.1v1` |
| **Foundry Nuke** | 17.1.1 (maps to 17.1v1) | `C:/Program Files/Nuke17.1v1` | `/usr/local/Nuke17.1v1` |

> [!WARNING]
> **Always use exact version requests (`==`) when multiple versions coexist**
>
> When multiple versions exist in the same package family, an unpinned request (e.g. `rez-env houdini`) resolves to the **latest** version (currently `22.0.368`). Publishing a newer Wrapper would silently upgrade every unpinned Launcher, Submitter, or script.
> Always use `==` for exact pinning (such as `houdini==20.5.278`), or source exact pinned requests from project configuration.

`houdini-20.5.278` is a version prefix request and also accepts extended versions such as `20.5.278.1`—writing the full build number with a hyphen is **not** an exact lock. A single `=` is invalid syntax. CLI requests, `requires`, and `variants` all share this request syntax.

| Request | Accepted Versions |
| :--- | :--- |
| `maya-2024` | `2024`, `2024.0`, `2024.1`, and any version with prefix `2024` |
| `maya==2024` | `2024` only (excludes `2024.0`) |
| `houdini==20.5.278` | `20.5.278` only |

See the [Rez 3.5.0 Package Requests documentation](https://github.com/AcademySoftwareFoundation/rez/blob/3.5.0/docs/source/basic_concepts.rst#package-requests).

> [!IMPORTANT]
> **Local Maya install policy: prevent dual MayaUSD module conflicts**
>
> Maya's default module search paths include the system shared modules directory (`C:/Program Files/Common Files/Autodesk Shared/Modules/Maya/<ver>` on Windows).
> If bundled MayaUSD was selected during Maya installation on a workstation or farm node, a local `mayausd.mod` will exist in that shared folder alongside the Rez package repository's version.
> To keep environments clean and avoid confusion, **deployment policy requires unchecking bundled MayaUSD during Maya install, or removing/disabling `mayausd.mod` from the local shared Modules folder afterward** (see [10-maya-usd-plugin-package](10-maya-usd-plugin-package.md)).

---

## 3. Seven Golden Rules for Cross-Platform Wrappers

Follow these rules strictly when authoring any DCC Wrapper `package.py`:

### 1. Branch on `system.platform`
Inside `commands()`, inspect the built-in `system.platform` attribute (`"windows"` vs `"linux"`).

### 2. Always use forward slashes `/`
Python and Rez handle forward slashes cleanly on Windows; avoiding `\` prevents string-escaping bugs.

### 3. Fail Fast on missing local installations
If the target DCC version is not installed on the executing machine, call `stop()` with a clear diagnostic message:
```python
import os
if not os.path.exists(dcc_root):
    stop(f"Target application install directory not found: {dcc_root}")
```
> [!NOTE]
> **When `stop()` executes**
>
> `commands()` runs only when **entering the environment or executing a command**. Baking a Context on a dispatcher (`rez-env -o job.rxt`) does not execute `commands()`, so a dispatcher without DCCs installed can still resolve dependencies and export `.rxt` files. `stop()` acts as a runtime guard on the executing farm node.

### 4. Define root variables and executable paths explicitly
- **Houdini**: Set `HFS` and `PATH.prepend("{hfs}/bin")`.
- **Maya**: Set `MAYA_LOCATION` and `PATH.prepend("{maya}/bin")`.
- **Nuke**: Prepend the Nuke install root to `PATH`, and provide cross-platform physical shims under `bin/windows/` and `bin/linux/` instead of relying on shell aliases.

### 5. Understand Rez's first-assignment overwrite semantics
> [!IMPORTANT]
> **Variable overwrite behavior and `HOUDINI_PATH`**
>
> In Rez, **the first time a Context modifies an environment variable, Rez overwrites any existing value from the parent environment** (unless that variable is listed in `parent_variables` in central config).
> This is why Houdini Wrappers must **never** guard with `if not defined("HOUDINI_PATH")`: if skipped, a downstream plugin's `prepend` becomes the first operation, wipes out the trailing `&`, and hides all built-in Houdini nodes. Base path variables must be initialized unconditionally by the host Wrapper.

### 6. Never leak embedded DCC Python into global `PYTHONPATH`
> [!CAUTION]
> **Prevent global Python pollution**
>
> Maya and Houdini ship custom-compiled Python builds and dedicated `site-packages`. Prepending a DCC's internal Python folder to global `PYTHONPATH` causes binary ABI collisions (segfaults or `DLL Load Failed`) when other Python interpreters or tools run inside the same environment. Let each DCC resolve its own internal Python via `HFS` / `MAYA_LOCATION`.

### 7. Rely on ELF `RPATH` on Linux; do not abuse `LD_LIBRARY_PATH`
> [!CAUTION]
> **Avoid shared library symbol collisions**
>
> Official Houdini, Maya, and Nuke binaries embed proper ELF `RPATH`/`RUNPATH` entries pointing to their own `.so` libraries. Prepending DCC directories to global `LD_LIBRARY_PATH` breaks other tools in the same shell with GCC/Qt/C++ runtime conflicts.

---

## 4. Central Repository Layout for Wrappers

All DCC Wrappers reside in central NAS `packages/`:

```text
X:/rez-system/packages/ (Linux: /mnt/x/rez-system/packages/)
├── houdini/
│   ├── 20.5.278/
│   │   └── package.py
│   └── 22.0.368/
│       └── package.py
├── maya/
│   ├── 2024/
│   │   └── package.py
│   └── 2027/
│       └── package.py
└── nuke/
    ├── 15.1.1/
    │   ├── package.py
    │   └── bin/
    │       ├── windows/
    │       │   ├── nuke.cmd
    │       │   ├── nukex.cmd
    │       │   └── nukestudio.cmd
    │       └── linux/
    │           ├── nuke
    │           ├── nukex
    │           └── nukestudio
    └── 17.1.1/
        ├── package.py
        └── bin/
            ├── windows/
            │   ├── nuke.cmd
            │   ├── nukex.cmd
            │   └── nukestudio.cmd
            └── linux/
                ├── nuke
                ├── nukex
                └── nukestudio
```
