# Payload Package Specification & Multi-Dimensional Variants

This document explains the counterpart to Wrapper packages in Rez: **Self-Contained / Payload Packages**. From a plugin maintenance perspective, it covers binary ABI compatibility, `rez-bind` base dependencies, nested `variants` directory layouts, `cachable` declarations, and `{root}` dynamic path resolution.

---

## 1. Wrapper Packages vs Payload Packages

| Dimension | Wrapper Package (Commercial DCC Host) | Payload Package (Plugins / Toolchains) |
| :--- | :--- | :--- |
| **Typical Examples** | Houdini, Maya, Nuke core applications | Arnold (HtoA / MtoA), Maya-USD, in-house C++ plugins |
| **Footprint** | A few KB (`package.py` plus optional launcher scripts) | Hundreds of MB to several GB (compiled binaries, plugins, scripts) |
| **File Location** | Local defaults on each workstation and farm node (`C:\Program Files`, `/opt`, etc.) | **Directly inside the central NAS repository** (`X:\rez-system\packages\...`; Linux: `/mnt/x/rez-system/packages/...`) |
| **Local Caching** | `cachable = False` (never copied) | Can declare `cachable = True` and `relocatable = True` |
| **Path Resolution** | Detects OS default local install path inside `commands()` | Uses `{root}` pointing directly to the active variant directory |

---

## 2. What Are `variants` (Multi-Dimensional Matrices)?

In VFX production, compiled C++ plugins (such as Arnold `.dll` or `.so` binaries) have strict **Binary ABI (Application Binary Interface) dependencies**:
1. An Arnold build compiled for Houdini 20.5.278 **cannot** be loaded into an incompatible Houdini build (risking undefined symbol errors or crashes).
2. Windows requires `.dll` binaries while Linux requires `.so` binaries.
3. **Cross-platform Python and compiler ABI dimensions**:
   - Plugins must match not only the host DCC build, but often also the Python and C++ compiler toolchain versions. Official `htoa.json` files vary by release: community-visible HtoA 6.3.6.0 / H20.5.445 manifests declare `HTOA_PY_SUFFIX` (`.py310`) and `HTOA_GCC_SUFFIX`, whereas an inspected official HtoA 6.5.1.0 / H21.0.631 manifest declares only Linux `_gcc11` and no Python suffix. **Suffix rules vary across versions and cannot be generalized.**
   - Compiler suffixes (`HTOA_GCC_SUFFIX`, e.g., `_gcc9`, `_gcc11`) apply primarily to Linux GCC toolchains.
   - Payloads placed inside each variant directory must match the host Houdini ABI exactly. **Never guess a build's default compiler or Python version (such as H20.5)**—run `hython -c "import hou, sys; print(hou.applicationPlatformInfo()); print(sys.version_info[:2])"` on the target host to inspect the platform build string (Windows e.g. `windows-x86_64-cl19.xx`, Linux e.g. `linux-x86_64-gcc...`) and the embedded Python major/minor version (`applicationPlatformInfo()` reports only platform and compiler) before selecting the matching HtoA release.

### 1. Prerequisite: `platform` Must Be Bound First
Before declaring `platform-windows` or `platform-linux` in any package, `rez-bind platform`, `arch`, and `os` must already be published in the central repository (see [01-central-server-and-global-config](01-central-server-and-global-config.md)); otherwise Rez raises `PackageFamilyNotFoundError: package family not found: platform`.

### 2. Rez Variant Declaration Syntax

In `package.py`, declare supported OS and host combinations as a 2D list:

```python
variants = [
    ["platform-windows", "houdini==20.5.278"],
    ["platform-linux", "houdini==20.5.278"]
]
```

---

## 3. Central Repository Directory Layout (Rez Nested Rules)

> [!IMPORTANT]
> **Rez nested variant directory rules**
>
> Rez does **not** concatenate requirements with underscores into a flat folder. Instead, it creates **nested subdirectories** in the exact order listed in `variants`. Exact-match characters such as `==` remain part of the directory name (e.g. `houdini==20.5.278`); the example below uses default non-hashed variant paths.

```text
X:/rez-system/packages/htoa/6.3.3.0/ (Linux: /mnt/x/rez-system/packages/htoa/6.3.3.0/)
├── package.py                                  # Package definition (variants and commands)
│
├── platform-windows/                           # Layer 1: OS platform
│   └── houdini==20.5.278/                      # Layer 2: Host DCC build
│       ├── config/                             # UI, icons, plugin config
│       ├── dso/                                # htoa.dll
│       ├── otls/                               # Arnold HDAs
│       ├── soho/                               # Arnold ROP / SOHO integration (required)
│       ├── toolbar/                            # Houdini shelves/toolbars
│       └── scripts/
│           ├── bin/ (kick.exe, maketx.exe, ai.dll)
│           └── python/
│
└── platform-linux/
    └── houdini==20.5.278/                      # Must match Linux host ABI (verify with hou.applicationPlatformInfo())
        ├── config/
        ├── dso/                                # htoa.so
        ├── otls/
        ├── soho/
        ├── toolbar/
        └── scripts/
            ├── bin/ (kick, maketx, libai.so)
            └── python/
```

> **Migrating existing packages**: Changing `houdini-20.5.278` to `houdini==20.5.278` narrows the version range **and** changes the variant payload subdirectory path on disk (same for Maya). Release a new package version with the updated definition and payload layout and regenerate `.rxt` contexts while keeping older versions intact for active jobs—never overwrite `package.py` or move payloads in place under an existing released version.

Only key directories are highlighted above. Always deploy the complete extract-only tree from the official installer as the variant root, preserving all original files and folders. `soho/` in particular is required for Arnold ROPs to override Houdini's factory SOHO paths.

> [!NOTE]
> **Variant binary placement & ABI verification**
>
> Official HtoA releases ship separate builds per Python and GCC toolchain (such as Linux GCC 11.2 / Python 3.11 or specific Windows builds). With the two-dimensional `variants` above, each `houdini==20.5.278` folder must hold the exact build matching that platform's `hou.applicationPlatformInfo()`. If a studio ever runs multiple Python or GCC versions on the same OS concurrently, extend `variants` with additional dimensions (such as `python-3.11`).

---

## 4. Dynamic `{root}` Expansion & Caching (`cachable`)

### 1. Dynamic `{root}` Resolution
Never hardcode storage paths inside Payload packages.
Use the built-in `{root}` token (or `this.root`). On a cache hit, it points into the local cache on either platform; otherwise it points into the repository:
- When loading `houdini==20.5.278` on Windows, `{root}` resolves dynamically to the following (manual-test default; with the formal `STUDIO_REZ_ROOT` it starts with `//nas/share/rez-system`):
  `X:/rez-system/packages/htoa/6.3.3.0/platform-windows/houdini==20.5.278`
- On Linux, `{root}` resolves dynamically to:
  `/mnt/x/rez-system/packages/htoa/6.3.3.0/platform-linux/houdini==20.5.278`

### 2. Cache Declarations: `cachable` & `relocatable`
To allow render farm nodes to cache the payload onto fast local SSD (`cache_packages_path`) and protect NAS bandwidth, declare both flags explicitly in `package.py`:

```python
# Declare that binaries in this package have no hardcoded install paths and can relocate safely
relocatable = True

# Allow Rez to copy this variant into the local package cache
cachable = True
```

If a package embeds hardcoded absolute paths, never set `relocatable = True`, or relocated cache copies will fail at runtime.

---

## 5. Implementation Guides

1. [09-htoa-arnold-houdini-plugin](09-htoa-arnold-houdini-plugin.md): Full HtoA binary payload layout, `HOUDINI_PATH` stacking, and standalone Kick rendering.
2. [10-maya-usd-plugin-package](10-maya-usd-plugin-package.md): Modular Autodesk Maya-USD payload layout, `.mod` integration, and Proxy Shape verification.
