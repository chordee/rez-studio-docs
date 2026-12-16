# Maya-USD Plugin Package Implementation Guide

This document demonstrates packaging **Autodesk Maya-USD** as a self-contained Rez Payload package using Autodesk's Maya Module (`.mod`) specification for clean registration, along with immutability and governance practices.

---

## 1. Repository Locations & Payload Structure

### 1. Package Definition
Placed at: `X:/rez-system/packages/maya_usd/0.28.0/package.py` (Linux: `/mnt/x/rez-system/packages/maya_usd/0.28.0/package.py`)

### 2. Physical Directory Tree (Official Dual-Layer Layout)

Official extracted Maya-USD releases contain both `MayaUSD` (plugin components) and `USD` (Pixar USD core libraries):

```text
X:/rez-system/packages/maya_usd/0.28.0/
├── package.py                                  # Rez package definition
│
├── platform-windows/
│   └── maya==2024/                             # Windows + Maya 2024 nested variant dir
│       ├── mayausd.mod                         # Autodesk module file (lowercase in official builds)
│       ├── mayausd/
│       │   ├── MayaUSD/                        # MayaUSD plugin & scripts
│       │   └── USD/                            # Pixar USD DLLs, schemas, python
│       └── ...
│
└── platform-linux/
    └── maya==2024/                             # Linux + Maya 2024 nested variant dir
        ├── mayausd.mod
        ├── mayausd/
        │   ├── MayaUSD/
        │   └── USD/
        └── ...
```

### 3. Essential Preparation: Inspecting & Relativizing `mayausd.mod` (Verified Against Official Install)

Inspecting an official Autodesk installation (`C:\Program Files\Autodesk\MayaUSD\Maya2027\0.36.0\mayausd.mod`) and vendor templates reveals the real module layout:

1. **Filename casing**: Official installations produce lowercase **`mayausd.mod`**.
2. **Module sections**: Official definitions include four module blocks: `USD`, `MayaUSD_LIB`, `MayaUSD`, and `MAYAHYDRA`.
3. **Windows DLL search paths built into `.mod`**:
   Inside `mayausd.mod`, Autodesk already declares the Windows Python 3.8+ DLL search paths:
   ```text
   PXR_USD_WINDOWS_DLL_PATH+:=bin
   PXR_USD_WINDOWS_DLL_PATH+:=lib
   PXR_USD_WINDOWS_DLL_PATH+:=plugin/usd
   ```
   Maya configures these DLL paths automatically when loading the module, so **Rez `package.py` does not need (and should not) declare them globally**.
4. **Relative path relocation rule**:
   - The `mayausd.mod` stored under the package root (`MayaUSD/<MayaVer>/<Version>/`) already uses relative paths (such as `+ USD 0.25.11 mayausd/USD`).
   - Copies placed in the system shared modules folder (`Common Files/Autodesk Shared/Modules/Maya/...`) expand those module roots to local absolute paths (`C:\Program Files\Autodesk\MayaUSD\...`).
   - **Key syntax rule**: Sub-paths like `icons:`, `plug-ins:`, and `scripts:` inside a `.mod` file are **relative to each `+` block's module root path, not relative to the `.mod` file itself**. Therefore, if starting from an absolute-path `.mod`, **replace only the absolute install prefix on lines starting with `+` with a relative prefix (`./...` or `mayausd/...`) and leave all sub-directives untouched**.

If converting an absolute-path `mayausd.mod` to relative paths, run:

```python
import logging
from pathlib import Path

log = logging.getLogger(__name__)

def relativize_mod(mod_file: Path, install_root: str) -> None:
    root = install_root.replace("\\", "/").rstrip("/")
    lines: list[str] = []
    for line in mod_file.read_text(encoding="utf-8").splitlines():
        if line.startswith("+") and root in line.replace("\\", "/"):
            line = line.replace("\\", "/").replace(root, ".")
            log.info("rewrote: %s", line)
        lines.append(line)
    mod_file.write_text("\n".join(lines) + "\n", encoding="utf-8")

# Relativize mayausd.mod inside the central package repository
relativize_mod(
    Path("X:/rez-system/packages/maya_usd/0.28.0/platform-windows/maya==2024/mayausd.mod"),
    "C:/Program Files/Autodesk/MayaUSD/Maya2024/0.28.0",  # <- original install root inside .mod
)
```

Once relativized, every module root resolves relative to `mayausd.mod` (`./mayausd/...`), working identically whether read from NAS or a local cache directory.

### 4. Module Load Precedence & Preventing Dual-Module Conflicts (Verified)

At startup, Maya searches directories listed in `MAYA_MODULE_PATH` before platform default module directories, evaluating paths in order. Prepending `{root}` guarantees the Rez package takes priority.

Autodesk's documented Windows/Linux default module search order is:
1. Application install modules folder (`<MAYA_LOCATION>/modules`)
2. Versioned user modules folder (Windows: `~/Documents/maya/<version>/modules`; Linux: `~/maya/<version>/modules`)
3. Shared user modules folder (Windows: `~/Documents/maya/modules`; Linux: `~/maya/modules`)
4. System-wide shared modules folder (Windows: `C:/Program Files/Common Files/Autodesk Shared/Modules/maya/<version>`; Linux: `/usr/autodesk/modules/maya/<version>` and `/usr/autodesk/modules/maya`)

> [!IMPORTANT]
> **Dual-module precedence test & deployment policy**
>
> If bundled MayaUSD was selected during Maya installation on a workstation or farm node, a local `mayausd.mod` exists in the system shared modules directory (`Common Files`). When entering a Rez environment, Maya sees two definitions for `MayaUSD`.
>
> **Machine-verified behavior (tested in Maya)**:
> - When Rez injects `env.MAYA_MODULE_PATH.prepend("{root}")`, the Rez path precedes all other module paths and Maya loads the Rez module first.
> - Even with `Common Files/.../mayausd.mod` left present on disk, `cmds.getModulePath(moduleName='MayaUSD')` returned the Rez package path rather than the local install (`assert 'Program Files' not in mod_path` passed).
>
> **Production deployment rule**:
> Despite Rez winning by search order, to prevent confusion or silent fallback to stale local builds if an environment fails to initialize properly, **uncheck bundled MayaUSD when installing Maya, or have IT/TD deployment scripts remove or rename `mayausd.mod` in the system shared Modules folder**.

---

## 2. Complete `package.py`

Since `mayausd.mod` already declares the plugin's `PATH`, `PYTHONPATH`, `MAYA_PLUG_IN_PATH`, `PXR_PLUGINPATH_NAME`, and `PXR_USD_WINDOWS_DLL_PATH`, **the cleanest and conflict-free approach in Rez is to inject `MAYA_MODULE_PATH` alone and delegate path setup to Maya's module system**:

```python
# -*- coding: utf-8 -*-
name = "maya_usd"

version = "0.28.0"

description = "Autodesk Maya USD Plugin (Universal Scene Description)"

authors = ["Autodesk", "Pixar"]

# Enable local package caching and relocation
relocatable = True
cachable = True

# Variant matrix binding OS platform and host Maya version
variants = [
    ["platform-windows", "maya==2024"],
    ["platform-linux", "maya==2024"]
]

def commands():
    # Single source of truth: delegate plugin paths to mayausd.mod via MAYA_MODULE_PATH.
    # Avoids duplicating MAYA_PLUG_IN_PATH / PYTHONPATH and prevents double registration.
    # Because mayausd.mod declares PXR_USD_WINDOWS_DLL_PATH internally, package.py omits it
    # to avoid polluting other tools in the Rez env before Maya loads the module.
    # Once Maya loads the .mod file, Maya and its child processes still inherit that variable.
    env.MAYA_MODULE_PATH.prepend("{root}")
```

> [!IMPORTANT]
> **Containing cross-DCC DLL pollution**
>
> In OpenUSD (`pxr/base/tf/__init__.py`), setting `PXR_USD_WINDOWS_DLL_PATH` causes Python on Windows to register those paths via `os.add_dll_directory` when importing `pxr`. Setting it globally in `package.py` could interfere with Houdini's own USD libraries in a mixed shell.
> **Keeping it inside `mayausd.mod`** defers injection until Maya initializes the module, protecting the pre-launch Rez environment. However, child processes spawned **from inside Maya** (such as `hython` or a submitter) still inherit Maya's modified environment—spawn clean shells or fresh `rez-env` contexts for cross-DCC subprocesses.

---

## 3. Package Immutability & Appending Variants

### 1. Under the Hood in Rez
Technically:
- Appending a new entry to the **end** of `variants` in an existing version (e.g. adding `["platform-windows", "maya==2025"]` to `0.28.0`) preserves existing variant indices, so older `.rxt` contexts keep resolving.
- Updating `package.py`'s mtime automatically invalidates Memcached's package definition cache.

### 2. Studio Governance Policy (Strongly Prefer Bumping Version)
Even though appending at the tail works technically, treating released packages as **strictly immutable** is best practice in studio pipelines:
- Prevents editing errors from breaking existing variant strings.
- When adding support for a new Maya version (such as Maya 2025), publish `0.28.1` or `0.29.0` with a clear release log for full show traceability.

---

## 4. In-Depth Verification Commands

> [!IMPORTANT]
> **Standalone `mayapy` call order: call `maya.standalone.initialize()` BEFORE `import pxr`**
>
> In headless `mayapy`, environment variables defined inside `.mod` files (`PATH`, `PYTHONPATH`, `PXR_USD_WINDOWS_DLL_PATH`) are parsed and applied only when `maya.standalone.initialize()` executes.
> Importing `pxr` or `mayaUsd` before `initialize()` on Windows raises `ImportError: DLL load failed` because the `.mod` DLL directories are not registered yet. Always initialize Maya standalone first.

### 1. Verify Module Relocation (Confirm Central/Cache Path, Never Local Default Install)
Verify via `mayapy` that `cmds.getModulePath(moduleName='MayaUSD')` is inside `REZ_MAYA_USD_ROOT`, the Variant directory Rez resolved (central NAS or local cache), rather than `C:/Program Files/...` or `/usr/autodesk/...`. Use script files for both checks, because Windows `cmd` breaks multi-line `mayapy -c` arguments.

Save as `verify_module.py`:

```python
import os
import maya.standalone
maya.standalone.initialize()
import maya.cmds as cmds

mod_path = cmds.getModulePath(moduleName='MayaUSD')
print('MayaUSD Module Path:', mod_path)
if not mod_path:
    raise SystemExit('Error: MayaUSD module not found!')

def normalize(path):
    return os.path.normcase(os.path.realpath(path))

variant_root = os.environ['REZ_MAYA_USD_ROOT']
if not normalize(mod_path).startswith(normalize(variant_root) + os.sep):
    raise SystemExit(f'Error: module path is outside the resolved Rez Variant: {variant_root}')
print('Module relative path relocation verified!')
```

Run it from the directory containing the script (same command on Windows and Linux):

```bash
rez-env maya==2024 maya_usd==0.28.0 -- mayapy verify_module.py
```

### 2. Plugin & DAG Hierarchy Verification (Transform + Proxy Shape)

Creating `mayaUsdProxyShape` directly without a parent creates an implicit `transform1`. Always create an explicit parent `transform` node when testing UFE stage binding:

Save as `verify_stage.py`:

```python
import maya.standalone
maya.standalone.initialize()
import maya.cmds as cmds

# (A) Load core Maya-USD plugin
cmds.loadPlugin('mayaUsdPlugin')
print('Maya-USD plugin loaded! Version:', cmds.pluginInfo('mayaUsdPlugin', q=True, v=True))

# (B) Create explicit transform + mayaUsdProxyShape hierarchy
transNode = cmds.createNode('transform', name='testUsdStage')
shapeNode = cmds.createNode('mayaUsdProxyShape', name='testUsdStageShape', parent=transNode)
print('USD Proxy Shape created:', shapeNode)

# (C) Verify Python UFE and USD Stage access
import mayaUsd.ufe
stage = mayaUsd.ufe.getStage('|testUsdStage|testUsdStageShape')
if not stage:
    raise SystemExit('Error: UFE returned no valid USD stage!')
print('UFE Stage acquired:', stage)
```

```bash
rez-env maya==2024 maya_usd==0.28.0 -- mayapy verify_stage.py
```

Expected output:
```text
# Windows manual-test path; formal deployments show //nas/share/rez-system/... or the local cache (Linux equivalent: /mnt/x/rez-system/packages/maya_usd/0.28.0/platform-linux/maya==2024/mayausd/MayaUSD/plugin/adsk)
MayaUSD Module Path: X:/rez-system/packages/maya_usd/0.28.0/platform-windows/maya==2024/mayausd/MayaUSD/plugin/adsk
Module relative path relocation verified!
Maya-USD plugin loaded! Version: 0.28.0
USD Proxy Shape created: testUsdStageShape
UFE Stage acquired: ...
```
Passing these checks verifies that the MayaUSD module relocates to the Rez repository, `mayaUsdPlugin` loads cleanly, the Proxy Shape builds properly, and UFE retrieves the USD stage. These tests do not cover render output, farm service account contexts, or the Linux variant, which must be verified separately on target hosts.
