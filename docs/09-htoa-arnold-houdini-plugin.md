# HtoA (Arnold for Houdini) Plugin Implementation Guide

This document demonstrates packaging **Arnold for Houdini (HtoA)** as a self-contained Rez Payload package supporting Windows/Linux artist workstations and render farm nodes, integrated with Local Package Cache.

---

## 1. Repository Locations & Payload Structure

### 1. Package Definition
Placed at: `X:/rez-system/packages/htoa/6.3.3.0/package.py` (Linux: `/mnt/x/rez-system/packages/htoa/6.3.3.0/package.py`)

### 2. Physical Directory Tree & Path Rules

> [!IMPORTANT]
> **Path configuration & ABI pairing notes**
>
> 1. **Executable paths and contents**: Inspected official `htoa.json` manifests prepend `HTOA_ROOT` to `HOUDINI_PATH` and `$HTOA_ROOT/scripts/bin` to `PATH`, without enumerating directory contents. Exact locations of Arnold CLI tools (`kick`, `maketx`) and core libraries (`ai.dll` / `libai.so`) listed below must be verified against the extracted official archive for every release deployed.
> 2. **Houdini/HtoA version pairing**: HtoA 6.3.3.0 + Houdini 20.5.278 is used here as an example pair. In production, download the exact HtoA build matching your studio's chosen Houdini Production/Daily Build.
> 3. **Cross-platform Python & compiler ABI matching**: Inspection of official `htoa.json` from HtoA 6.5.1.0 / Houdini 21.0.631 showed a `HTOA_GCC_SUFFIX` (`_gcc11`) for Linux `gcc.11.2` only, and no Python suffix—so no single JSON can be treated as a universal ABI rule across versions. Always match the HtoA installer to the exact Houdini ABI on the target machine. **Never guess default compiler or Python versions (such as for H20.5)**; run `hython -c "import hou, sys; print(hou.applicationPlatformInfo()); print(sys.version_info[:2])"` on the target host (the first line reports platform and compiler, e.g. `windows-x86_64-cl19.xx` or `linux-x86_64-gcc...`; the second reports the embedded Python major/minor version) and compare both before choosing the HtoA release, otherwise loading the DSO will crash with binary incompatibility.

```text
X:/rez-system/packages/htoa/6.3.3.0/
├── package.py                                  # Rez package definition
│
├── platform-windows/
│   └── houdini==20.5.278/                      # Windows + H20.5.278 nested variant dir
│       ├── config/                             # UI, icons, plugin config
│       ├── dso/                                # htoa.dll, arnold_dso.dll
│       ├── otls/                               # arnold_operators.hda, arnold_vop.hda
│       ├── soho/                               # Arnold ROP / SOHO integration (required)
│       ├── toolbar/                            # Houdini shelves
│       └── scripts/
│           ├── bin/                            # kick.exe, maketx.exe, ai.dll
│           └── python/                         # htoa module and arnold.py
│
└── platform-linux/
    └── houdini==20.5.278/                      # Linux + H20.5.278 nested variant dir
        ├── config/
        ├── dso/                                # htoa.so
        ├── otls/
        ├── soho/
        ├── toolbar/
        └── scripts/
            ├── bin/                            # kick, maketx, libai.so
            └── python/
```

> [!IMPORTANT]
> **Payload must preserve the full official release root**
>
> The tree above highlights key folders only and is not a selective copy allow-list. Extract the complete official HtoA installer into each variant root without pruning files or subdirectories. Autodesk specifically notes that `soho/` must precede Houdini's factory SOHO path; omitting it breaks Arnold ROP output. `HOUDINI_PATH.prepend("{root}")` lets Houdini derive `dso`, `otls`, `scripts`, `soho`, `toolbar`, and `config` automatically from the full root.

---

## 2. Complete `package.py`

```python
# -*- coding: utf-8 -*-
name = "htoa"

version = "6.3.3.0"

description = "Solid Angle / Autodesk Arnold for SideFX Houdini (HtoA)"

authors = ["Autodesk", "Solid Angle"]

# Enable local package caching and relocation
relocatable = True
cachable = True

# Binary ABI variant matrix (strictly aligned with host DCC builds)
variants = [
    ["platform-windows", "houdini==20.5.278"],
    ["platform-linux", "houdini==20.5.278"]
]

# CLI tools exposed by this package
tools = [
    "kick",
    "maketx",
    "oiiotool"
]

def commands():
    # 1. Core injection: prepend active variant root to HOUDINI_PATH
    # Note: official installers drop a JSON file into Houdini's packages dir;
    # in Rez, prepending {root} to HOUDINI_PATH is the standard dynamic equivalent
    # so Houdini derives dso, otls, scripts, soho, toolbar, and config paths automatically.
    env.HOUDINI_PATH.prepend("{root}")

    # 2. Expose standalone Arnold CLI binaries (kick, maketx) and shared libraries
    # Official htoa.json appends/prepends scripts/bin to PATH; verify contents per release
    env.PATH.prepend("{root}/scripts/bin")

    # Note: do NOT set PYTHONPATH here.
    # When Houdini loads `hou`, it appends each $HOUDINI_PATH entry's scripts/python to sys.path,
    # making HtoA Python modules importable inside Houdini/hython automatically.
    # Inspected htoa.json files (HtoA 6.3.6.0/H20.5.445 and 6.5.1.0/H21.0.631) do not set PYTHONPATH;
    # adding it globally would expose HtoA Python modules to unrelated Python processes in the Rez env.

    # 3. NEVER add {root}/dso to ARNOLD_PLUGIN_PATH!
    # dso/ holds Houdini DSO plugins (htoa.dll / htoa.so), already loaded via HOUDINI_PATH.
    # Adding it to ARNOLD_PLUGIN_PATH causes Arnold to treat them as Arnold shaders/plugins and warn/crash.
    # Leave ARNOLD_PLUGIN_PATH for studio custom Arnold shaders.
```

---

## 3. Technical Details & Variable Stacking

### 1. `HOUDINI_PATH` Stacking (Wrapper + Payload Coexistence)
In [04-houdini-wrapper-package](04-houdini-wrapper-package.md), the Houdini Wrapper sets `env.HOUDINI_PATH = "&"`.
When both `houdini==20.5.278` and `htoa==6.3.3.0` are resolved together:
* The resulting variable becomes (manual-test default; formal deployments start with `//nas/share/rez-system`, or the local cache path on a cache hit):
  `X:/rez-system/packages/htoa/6.3.3.0/platform-windows/houdini==20.5.278;&`
* The trailing `&` preserves Houdini's built-in nodes while `{root}` prioritizes Arnold nodes and shaders.

### 2. Dependency Constraint for Standalone `kick` Rendering
> [!IMPORTANT]
> **Host dependency notice**
>
> Because `htoa` variants declare `houdini==20.5.278`, running `rez-env htoa -- kick` also **resolves the Houdini Wrapper package**.
> Consequently, pure render nodes invoking HtoA's bundled `kick` must also have the matching Houdini version installed locally (otherwise the Houdini Wrapper's `stop()` guard aborts execution). If your farm uses dedicated CPU/GPU nodes without Houdini installed, package a separate standalone `arnold_core` Rez package.

---

## 4. Verification Commands

### 1. Verify HtoA Python Module Loading Inside Houdini
Run in a Windows or Linux terminal:

```bash
rez-env houdini==20.5.278 htoa==6.3.3.0 -- hython -c "import htoa; print('HtoA loaded from:', htoa.__file__)"
```

Because `package.py` omits `PYTHONPATH`, this also verifies that Houdini locates `{root}/scripts/python` via `HOUDINI_PATH`; the printed path should point inside the active HtoA variant directory.

### 2. Verify Standalone Arnold CLI
```bash
rez-env houdini==20.5.278 htoa==6.3.3.0 -- kick -info
```
