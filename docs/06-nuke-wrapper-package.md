# Nuke Wrapper Package Cross-Platform Implementation Guide

This document provides the standard cross-platform Wrapper `package.py` implementation for Foundry Nuke supporting Windows/Linux artist workstations and render farm nodes, using physical cross-platform shims in place of shell aliases and conditional isolation for `~/.nuke` and temp directories (shim and farm isolation behavior await real Windows/Linux verification).

---

## 1. Repository Layout & Shim Architecture

### 1. Package Directory Structure
On Windows `cmd`, Rez implements `alias()` via `doskey`, which fails completely in non-interactive batch scripts and Deadline render workers, and PowerShell alias functions have quoting pitfalls with paths containing spaces. On Linux, Rez's bash plugin implements `alias()` via `export -f` shell functions, which are not executable files in `PATH` and fail when invoked from non-bash shells or Python `subprocess` without bash.
**The recommended solution is to ship physical cross-platform shims inside the Wrapper, separated into `bin/windows/` and `bin/linux/`**, preventing tools such as Git Bash on Windows from picking up extensionless POSIX scripts:

```text
X:/rez-system/packages/nuke/ (Linux: /mnt/x/rez-system/packages/nuke/)
├── 15.1.1/
│   ├── package.py
│   └── bin/
│       ├── windows/
│       │   ├── nuke.cmd             # Windows command shim
│       │   ├── nukex.cmd
│       │   └── nukestudio.cmd
│       └── linux/
│           ├── nuke                 # Linux POSIX shell shim (LF + chmod +x)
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

### 2. Shim Script Contents

Shims on both platforms avoid hardcoding the executable name and instead read `NUKE_EXE` exported by `package.py` (e.g., `Nuke15.1.exe` or `Nuke15.1`). When `STUDIO_NUKE_FARM_HOME` is non-empty, the shim overrides `HOME` strictly inside the launched Nuke process scope; workstations clear any inherited `STUDIO_NUKE_FARM_HOME` so farm paths are never picked up accidentally. Shims on both platforms also unset `NUKE_TEMP_DIR` when it is empty, so Nuke never receives an empty temp path (unlike `cmd` and Windows PowerShell 5.1, PowerShell 7.5+ and `rex.Python` preserve empty-string environment variables). Per [Foundry documentation](https://support.foundry.com/hc/en-us/articles/207271649-Q100048-Locating-the-default-nuke-directory), when `HOME` is unset on Windows, Nuke locates `.nuke` using `HOMEDRIVE` and `HOMEPATH`. All versions share the exact same `bin/` files and can be copied verbatim when adding new versions.

#### Windows (`bin/windows/*.cmd`)

**`bin/windows/nuke.cmd`**:
```cmd
@echo off
setlocal
if defined STUDIO_NUKE_FARM_HOME set "HOME=%STUDIO_NUKE_FARM_HOME%"
if not defined NUKE_TEMP_DIR set "NUKE_TEMP_DIR="
"%NUKE_LOCATION%\%NUKE_EXE%" %*
```

**`bin/windows/nukex.cmd`**:
```cmd
@echo off
setlocal
if defined STUDIO_NUKE_FARM_HOME set "HOME=%STUDIO_NUKE_FARM_HOME%"
if not defined NUKE_TEMP_DIR set "NUKE_TEMP_DIR="
"%NUKE_LOCATION%\%NUKE_EXE%" --nukex %*
```

**`bin/windows/nukestudio.cmd`**:
```cmd
@echo off
setlocal
if defined STUDIO_NUKE_FARM_HOME set "HOME=%STUDIO_NUKE_FARM_HOME%"
if not defined NUKE_TEMP_DIR set "NUKE_TEMP_DIR="
"%NUKE_LOCATION%\%NUKE_EXE%" --studio %*
```

#### Linux (`bin/linux/*`)

Files must use Unix **LF** line endings with executable permissions (`chmod +x bin/linux/*`), and Linux NAS mounts (NFS/CIFS) must preserve execute bits (must not be mounted `noexec`):

**`bin/linux/nuke`**:
```sh
#!/usr/bin/env sh
if [ -n "${STUDIO_NUKE_FARM_HOME:-}" ]; then
    export HOME="${STUDIO_NUKE_FARM_HOME}"
fi
if [ -z "${NUKE_TEMP_DIR:-}" ]; then
    unset NUKE_TEMP_DIR
fi
exec "${NUKE_LOCATION}/${NUKE_EXE}" "$@"
```

**`bin/linux/nukex`**:
```sh
#!/usr/bin/env sh
if [ -n "${STUDIO_NUKE_FARM_HOME:-}" ]; then
    export HOME="${STUDIO_NUKE_FARM_HOME}"
fi
if [ -z "${NUKE_TEMP_DIR:-}" ]; then
    unset NUKE_TEMP_DIR
fi
exec "${NUKE_LOCATION}/${NUKE_EXE}" --nukex "$@"
```

**`bin/linux/nukestudio`**:
```sh
#!/usr/bin/env sh
if [ -n "${STUDIO_NUKE_FARM_HOME:-}" ]; then
    export HOME="${STUDIO_NUKE_FARM_HOME}"
fi
if [ -z "${NUKE_TEMP_DIR:-}" ]; then
    unset NUKE_TEMP_DIR
fi
exec "${NUKE_LOCATION}/${NUKE_EXE}" --studio "$@"
```

---

## 2. Complete `package.py`

```python
# -*- coding: utf-8 -*-
name = "nuke"

# Use standard Rez numeric version 15.1.1 (corresponding to Foundry release 15.1v1)
# so Rez does not split "15.1v1" into [15, "1v1"] and fail to match "nuke-15.1"
version = "15.1.1"

description = "Foundry Nuke DCC Wrapper Package (Default Installation)"

authors = ["Studio Pipeline Team"]

# Wrappers are pointers only and must never be copied into the local package cache
cachable = False

tools = [
    "nuke",
    "nukex",
    "nukestudio"
]

def commands():
    import os

    # 1. Construct Foundry directory naming "15.1v1" from Rez version 15.1.1
    # v[0]=15, v[1]=1, v[2]=1 -> "15.1v1"
    v = this.version
    foundry_ver = f"{v[0]}.{v[1]}v{v[2]}"

    # 2. Resolve official default install path by OS
    if system.platform == "windows":
        nuke_root = f"C:/Program Files/Nuke{foundry_ver}"
    elif system.platform == "linux":
        nuke_root = f"/usr/local/Nuke{foundry_ver}"
    else:
        stop(f"Unsupported OS platform: {system.platform}")

    # 3. Fail fast if the local installation does not exist
    if not os.path.exists(nuke_root):
        stop(
            f"[Rez Wrapper] Foundry Nuke installation directory not found!\n"
            f"Expected path: {nuke_root}\n"
            f"Verify that Nuke is installed at the official default location on this host."
        )

    # 4. Core environment configuration
    env.NUKE_LOCATION = nuke_root

    # Prepend Nuke install root to PATH (exposes Nuke15.1.exe / Nuke15.1)
    env.PATH.prepend(nuke_root)

    # 5. Cross-platform physical shims (replaces Windows doskey and Linux bash export -f aliases)
    if system.platform == "windows":
        # Export executable filename for generic Windows shims (15.1.1 -> Nuke15.1.exe)
        env.NUKE_EXE = f"Nuke{v[0]}.{v[1]}.exe"
        env.PATH.prepend("{root}/bin/windows")
    else:
        env.NUKE_EXE = f"Nuke{v[0]}.{v[1]}"
        env.PATH.prepend("{root}/bin/linux")

    # 6. Conditional farm isolation: isolate ~/.nuke and temp dir on farm nodes only
    # Nuke reads .nuke/ under HOME (falling back to HOMEDRIVE+HOMEPATH on Windows when HOME is unset).
    # To avoid overwriting HOME globally for other tools in the same Rez env (SSH, Git, Rez, etc.),
    # export STUDIO_NUKE_FARM_HOME here and let the physical shim scope HOME solely to the Nuke process.
    prefs_root = "/var/cache/farm-prefs" if system.platform == "linux" else "C:/farm-prefs"
    nuke_farm_home = f"{prefs_root}/nuke"
    nuke_farm_temp = f"{nuke_farm_home}/temp"
    if defined("STUDIO_FARM_NODE") and getenv("STUDIO_FARM_NODE") == "1":
        if not os.path.isdir(nuke_farm_home):
            stop(
                f"[Rez Wrapper] Nuke farm preference directory not found!\n"
                f"Expected path: {nuke_farm_home}\n"
                f"Pre-create the directory and grant Worker write access per deployment rules (see 02 Section 2)."
            )
        env.STUDIO_NUKE_FARM_HOME = nuke_farm_home
        env.NUKE_TEMP_DIR = nuke_farm_temp
    else:
        if defined("STUDIO_NUKE_FARM_HOME"):
            env.STUDIO_NUKE_FARM_HOME = ""
        if defined("NUKE_TEMP_DIR"):
            inherited_temp = os.path.normpath(getenv("NUKE_TEMP_DIR"))
            if os.path.normcase(inherited_temp) == os.path.normcase(nuke_farm_temp):
                env.NUKE_TEMP_DIR = ""
```

`17.1.1/package.py` uses the identical content with `version = "17.1.1"`. The generic version formatting builds `17.1v1` and exports `NUKE_EXE=Nuke17.1.exe`/`Nuke17.1` for the shims, requiring zero edits inside `bin/windows/` or `bin/linux/`.

---

## 3. Environment Variables & Farm Rendering Pitfalls

1. **Replace `alias()` with cross-platform physical shims**:
   On Windows `cmd`, `alias()` uses `doskey` (which fails in non-interactive farm/CI calls), and PowerShell function aliases struggle with quoted arguments. On Linux, Rez's bash plugin uses `export -f` shell functions, which cannot be invoked directly via `subprocess` outside bash. Shipping `bin/windows/*.cmd` and `bin/linux/*` resolves executables cleanly through `PATH` without shell alias dependencies.

   > [!WARNING]
   > **Shims and farm isolation await real Windows/Linux verification**
   >
   > Both the dual-platform shims and farm preference isolation have not yet been tested end-to-end on live machines. Before production rollout, test `15.1.1` and `17.1.1` on:
   > - Windows: invoke `nuke`, `nukex`, and `nukestudio` from `cmd`, PowerShell, and non-interactive Deadline batch runs to verify argument forwarding (`-t`, `-x -F 1-100`), `setlocal`-scoped `HOME` isolation, and that an empty `NUKE_TEMP_DIR` (e.g., under PowerShell 7.5+) is absent from the launched Nuke process.
   > - Linux: verify the NAS mount allows execution (not `noexec`), `bin/linux/*` files have LF endings and `+x` bits, both bash and non-bash `subprocess` invocations succeed, and an empty `NUKE_TEMP_DIR` is absent from the launched Nuke process.

2. **Nuke CLI `-c` flag pitfall**:
   > [!WARNING]
   > **Nuke `-c` does NOT execute a Python inline string**
   >
   > Unlike `python -c "print(1)"`, Nuke's `-c <size>` sets the **disk/memory cache size**. To run Python headless via Nuke CLI, write a `.py` file and execute `nuke -t test_script.py`.
3. **Do not set `LD_LIBRARY_PATH` manually**:
   Official Nuke binaries embed full ELF `RPATH` entries; prepending `LD_LIBRARY_PATH` risks dynamic-library conflicts with external tools.
4. **Conditional farm isolation: `STUDIO_NUKE_FARM_HOME` & `NUKE_TEMP_DIR`**:
   - **Switching back to workstation**: In Rez 3.5.0, the [`rex.Python` interpreter](https://github.com/AcademySoftwareFoundation/rez/blob/3.5.0/src/rez/rex.py) implements `unsetenv()` as a no-op, and `apply_environ()` only `update()`s the target environment. A variable removed with `unsetenv()` therefore keeps its inherited value when the context is applied through `ResolvedContext.apply()` or `execute_command(parent_environ=...)`. The workstation branch instead overwrites inherited `STUDIO_NUKE_FARM_HOME` with an empty string, which the shims treat as unset, so the workstation's `HOME` is preserved. `NUKE_TEMP_DIR` is emptied only when its normalized path matches the platform's farm temp path, preserving custom user temp paths; both the Windows and Linux shims then unset the empty value before launching Nuke.
   - **Why `--safe` is not enabled routinely on the farm**: `--safe` skips `~/.nuke`, **but also disables `NUKE_PATH` and third-party OFX plugins**, breaking studio/show gizmos and tools on farm renders. Reserve `--safe` for manual troubleshooting.
   - **Why `HOME` is scoped in the shim instead of `commands()`**: Modifying `HOME` globally in `commands()` would affect Git, SSH, or Rez itself inside the same `rez-env`. Exporting `STUDIO_NUKE_FARM_HOME` and applying `HOME` only inside the shim isolates the override to Nuke (with `NUKE_TEMP_DIR` pointed to the pre-created `farm-prefs/nuke/temp` from 02 Section 2).
   - **Bypassing the shim**: If a farm plugin invokes `Nuke15.1`/`Nuke15.1.exe` directly instead of the `nuke` shim, `HOME` will not be switched automatically. Farm dispatchers should invoke the `nuke` shim (or set `HOME` explicitly).
   - **Licensing**: `foundry_LICENSE` specifies the RLM license server. If using login-based licensing, inspect [Foundry's login token directory documentation](https://support.foundry.com/hc/en-us/articles/14178296382226-Q100681-How-to-fix-system-lock-Failed-to-lock-during-LicenseInterprocessLockTryGuard-in-Nuke-14-0-and-above) as the Worker user: Linux defaults to `$HOME/.local/share/Foundry/Tokens` (verify accessibility after shim `HOME` redirection), whereas Windows uses `%LOCALAPPDATA%\Foundry\Tokens` (unaffected by `HOME`).
   - **Same-node concurrency**: Concurrent Nuke farm tasks on the same host share `farm-prefs/nuke`; per-task isolation must be managed by the dispatcher if required. Windows/Linux farm isolation awaits real-machine testing.

---

## 4. Verification Commands

### 1. Headless Terminal Mode Verification
Create a temporary test script and run Nuke in terminal mode:

```powershell
# Windows (invokes bin/windows/nuke.cmd shim via rez-env)
# PowerShell 5.1 Set-Content defaults to system ANSI code page (e.g. cp950), causing Python SyntaxError on UTF-8 text; specify -Encoding UTF8
Set-Content -Path "$env:TEMP\test_nuke.py" -Encoding UTF8 -Value "import nuke; print('Nuke core loaded! Version:', nuke.NUKE_VERSION_STRING)"

rez-env nuke==15.1.1 -- nuke -t "$env:TEMP\test_nuke.py"
rez-env nuke==17.1.1 -- nuke -t "$env:TEMP\test_nuke.py"
```

```bash
# Linux (invokes bin/linux/nuke shim via rez-env)
cat <<'EOF' > /tmp/test_nuke.py
import nuke
print("Nuke core loaded! Version:", nuke.NUKE_VERSION_STRING)
EOF

rez-env nuke==15.1.1 -- nuke -t /tmp/test_nuke.py
rez-env nuke==17.1.1 -- nuke -t /tmp/test_nuke.py
```

Expected output (for `15.1.1` and `17.1.1` respectively):
```text
Nuke core loaded! Version: 15.1v1
Nuke core loaded! Version: 17.1v1
```

### 2. Farm Render CLI Verification
```bash
rez-env nuke==15.1.1 -- nuke -x -F 1-100 /mnt/x/jobs/comp/shot010_comp.nk
```
