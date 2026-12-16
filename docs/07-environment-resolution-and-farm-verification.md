# Rez Environment Resolution & Farm Verification Walkthrough

This document provides end-to-end simulation steps covering workstation resolution, Memcached hit verification, TD local override isolation (Track B), and cross-platform Context farm dispatch.

> **Rez 3.5.0 Windows Validation (2026-11-15)**: Tested via standalone Python 3.11 production install against existing central config. Both 3.4.0 and 3.5.0 resolved `houdini-22.0.429 maya-2027 nuke-17.0.1`; 3.5.0 loaded a `.rxt` saved by 3.4.0 and executed `hython` to print the Houdini version. `P:` (a local `SUBST` drive pointing to `D:`) resolved `P:/rez-system/packages` directly, and cross-drive synchronous package cache copy succeeded using an isolated test package. This validation did **not** cover NAS/UNC package repos, farm service accounts, Linux, Maya/Nuke launches, or actual renders; Memcached was unresponsive during the test, confirming failover degradation only (hit rate unverified). Docs now target 3.5.0 as baseline; upgrade existing hosts using the workflow in 00.

---

## Scenario 1: Workstation Multi-DCC Resolution & Memcached Cache Check

### 1. First Resolve (Cold Resolve)
Run a multi-DCC resolve request on an artist workstation (Windows or Linux):

```powershell
# Windows PowerShell: request Houdini 20.5.278, Maya 2024, and Nuke 15.1.1
rez-env houdini==20.5.278 maya==2024 nuke==15.1.1 -- python -c "import os; print('HFS:', os.environ.get('HFS')); print('MAYA_LOCATION:', os.environ.get('MAYA_LOCATION')); print('NUKE_LOCATION:', os.environ.get('NUKE_LOCATION'))"
```

```bash
# Linux: unversioned `python` is not guaranteed (PEP 394), so print the variables with printenv
rez-env houdini==20.5.278 maya==2024 nuke==15.1.1 -- printenv HFS MAYA_LOCATION NUKE_LOCATION
```

* **Internal behavior**:
  1. Rez scans `packages_path` and reads `package.py` for `houdini`, `maya`, and `nuke` from the central NAS (`X:/rez-system/packages` or `/mnt/x/rez-system/packages`).
  2. After resolving without conflicts, Rez serializes the resolved graph.
  3. With `resolve_caching = True`, Rez writes the resolve result to Memcached at `192.168.0.221:11211`.
* **Expected output**:
  ```text
  # Windows
  HFS: C:/Program Files/Side Effects Software/Houdini 20.5.278
  MAYA_LOCATION: C:/Program Files/Autodesk/Maya2024
  NUKE_LOCATION: C:/Program Files/Nuke15.1v1

  # Linux (printenv prints values only, in request order)
  /opt/hfs20.5.278
  /usr/autodesk/maya2024
  /usr/local/Nuke15.1v1
  ```

> [!NOTE]
> **Combined multi-DCC environment is for testing only**
>
> All three DCCs are requested together here solely to verify Wrapper environment variables. Because Nuke lacks an isolated `bin/` directory for its core install, its entire install root (including Nuke's embedded `python`/`python.exe` and shared libraries) is prepended to `PATH`, so running `python` inside this combined shell may invoke a DCC's bundled Python rather than system Python. In production, request only one DCC and its plugins per environment.

### 2. Second Resolve (Hot Cache Hit)
Repeat the exact request on the same or another workstation:

```bash
rez-env houdini==20.5.278 maya==2024 nuke==15.1.1 -- echo "Environment Resolved"
```

* **Internal behavior**:
  Rez matches the request signature against Memcached, skipping the repeated solve and reducing NAS `stat`/`read` traffic. Timings have not been measured in this environment.
* **Inspect Memcached statistics**:
  ```bash
  rez-memcache --stats
  ```
  Compare stats immediately before and after running identical requests with other traffic isolated; increases in `cmd_get` and `get_hits` confirm Memcached hits, though those counters can also reflect package-definition or directory-listing cache hits rather than resolve-cache hits alone. If the server reports unreachable, restore connectivity before retesting—successful resolution alone does not prove Memcached is active.

### 3. Switching to Newer Project Versions

Multiple DCC versions coexist cleanly in the central repository. Newer shows establish isolated contexts via exact requests (`==`):

```powershell
# Windows PowerShell
rez-env houdini==22.0.368 maya==2027 nuke==17.1.1 -- python -c "import os; print('HFS:', os.environ.get('HFS')); print('MAYA_LOCATION:', os.environ.get('MAYA_LOCATION')); print('NUKE_LOCATION:', os.environ.get('NUKE_LOCATION'))"
```

```bash
# Linux
rez-env houdini==22.0.368 maya==2027 nuke==17.1.1 -- printenv HFS MAYA_LOCATION NUKE_LOCATION
```

Expected output:

```text
# Windows
HFS: C:/Program Files/Side Effects Software/Houdini 22.0.368
MAYA_LOCATION: C:/Program Files/Autodesk/Maya2027
NUKE_LOCATION: C:/Program Files/Nuke17.1v1

# Linux
/opt/hfs22.0.368
/usr/autodesk/maya2027
/usr/local/Nuke17.1v1
```

Old and new Wrappers never overwrite each other; each exact request set generates distinct resolve entries and cache keys.

Newer DCCs require matching plugin builds. Because `htoa==6.3.3.0` variants declare `houdini==20.5.278` and `maya_usd==0.28.0` declares `maya==2024`, running `rez-env houdini==22.0.368 htoa==6.3.3.0` intentionally fails with a version conflict. This is expected ABI protection: build and release matching HtoA/Maya-USD versions for newer DCC builds rather than sharing plugins across DCC versions.

---

## Scenario 2: Pipeline TD Local Dev Isolation (Track B Override)

When a TD develops a new feature in an in-house tool such as `studio_pipeline` without disrupting production:

### 1. Create a Local Package
The TD verifies `STUDIO_REZ_DEV=1` is set on their own account, then creates `%USERPROFILE%\rez-client\packages\studio_pipeline\1.2.1\package.py` (Linux: `~/rez-client/packages/studio_pipeline/1.2.1/package.py`). Regular artist accounts lack this variable and ignore local dev packages:

```python
name = "studio_pipeline"
# Note: in Rez version ordering, "studio_pipeline-1.2.1-beta" sorts HIGHER than "1.2.1"
# because extra tokens are treated as newer. To strictly override an existing release,
# keep the exact version number (e.g. 1.2.0) or request 1.2.1 explicitly.
version = "1.2.1"

def commands():
    env.STUDIO_PIPELINE_MODE = "DEV_LOCAL"
```

> **Same-name, same-version repository shadowing**: If both the local repo and central repo contain the same package name and exact same version, Rez uses only the package definition found first in `packages_path` and **does not merge variants across repositories**. For example, a local version with only a Windows variant will not inherit the Linux variant from the central repo. This is existing Rez behavior clarified in the 3.5.0 docs; include all required variants locally or use a distinct dev version.

### 2. Verify Track B Precedence
Run locally as the TD:

```powershell
# Windows PowerShell
rez-env studio_pipeline==1.2.1 -- python -c "import os; print(os.environ.get('STUDIO_PIPELINE_MODE'))"
# Output: DEV_LOCAL
```

```bash
# Linux
rez-env studio_pipeline==1.2.1 -- printenv STUDIO_PIPELINE_MODE
# Output: DEV_LOCAL
```

> [!CAUTION]
> **Real farm risk during TD local testing**
>
> Other artists do not set `STUDIO_REZ_DEV`, so their `packages_path` excludes `~/rez-client/packages` and local TD work cannot pollute them.
> **The high-risk scenario is when the TD submits a render job**:
> If the TD's session depends on `studio_pipeline==1.2.1` that exists only in their local repository, farm jobs pass `--no-local`, cannot find that version, and fail immediately. Always publish changes to the central repository via `rez-release` before submitting farm jobs.

---

## Scenario 3: Frozen Contexts & Cross-Platform Farm Dispatch (Windows -> Linux Example)

Simulating an artist on Windows submitting a Houdini render executed by Linux farm nodes:

### 1. Workstation: Submit Package Request List & Timestamp
When submitting from Windows, the Submitter records the exact resolved requests and submission timestamp into job metadata:

```json
{
  "packages": ["houdini==20.5.278", "htoa==6.3.3.0", "studio_pipeline==1.2.0"],
  "timestamp": 1790000000,
  "scene_file": "X:/projects/prj_demo/shots/sh010/fx.hip"
}
```

`timestamp` is the Unix epoch recorded **at submission time** (e.g., `int(time.time())` in Python; `1790000000` above is illustrative). Farm resolvers pass this to `rez-env --time` to exclude packages released after submission so the farm matches the workstation's package state. Do not hardcode a static example timestamp in production or newer releases will be ignored.

`--time` alone does not guarantee a reproducible package state:
- **Packages without a timestamp are never excluded.** `rez-build --install` and `rez-release` record one automatically, but a `package.py` copied into the repository by hand has none unless you add it.
- **In-place edits are invisible.** Rez compares only the recorded timestamp, so changing a released package's contents affects older jobs too.

Release packages through Rez, never modify a released version, and keep exact version requests (`==`).

### 2. Dispatcher / Farm Adapter: Path Mapping & Target `.rxt` Baking
Before execution on Linux farm nodes, the farm adapter (e.g., Deadline Path Mapping):
1. Translates scene paths from `X:/projects/...` to `/mnt/x/projects/...`.
2. Invokes Rez on the target platform (Linux) to bake a platform-specific `.rxt` Context:

```bash
# Bake the Context on a Linux farm host (or Linux dispatcher)
# Studio convention (submitter/adapter scripts are not included in this repo):
# Submitter writes Unix epoch seconds to "timestamp"; farm adapter exports SUBMIT_EPOCH
rez-env houdini==20.5.278 htoa==6.3.3.0 studio_pipeline==1.2.0 \
    --time "$SUBMIT_EPOCH" \
    --no-local \
    -o /mnt/x/jobs/1024/linux_env.rxt
```

### 3. Farm Node: Restore Context & Execute Render

```bash
# Restore the Linux-specific context via -i (input)
rez-env -i /mnt/x/jobs/1024/linux_env.rxt -- hython /mnt/x/jobs/1024/render_script.py
```

(The reverse direction works identically: if a job is submitted from a **Linux workstation** with `/mnt/x/projects/...`, the farm adapter maps paths back to the UNC path `//nas/share/projects/...` and resolves `windows_env.rxt` on Windows before execution. Do not map to `X:/projects/...`: Windows service accounts may not see a user's mapped drives (see [01 Section 2](01-central-server-and-global-config.md)). Confirm under the actual Worker identity that the scene and its dependent assets open.)

#### Emergency: package cache unavailable

`--no-pkg-cache` applies only when `rez-env` performs a new resolve. Loading an existing `.rxt` with `-i` uses the caching setting stored in that file and ignores the flag, so an unwritable cache still aborts the job. To bypass the cache for an existing Context, set **both** variables (disabling only writes is not enough):

```powershell
# Windows: use a throwaway PowerShell session, since these persist until it closes
$env:REZ_READ_PACKAGE_CACHE = "0"
$env:REZ_WRITE_PACKAGE_CACHE = "0"
rez-env -i //nas/share/jobs/1024/windows_env.rxt -- hython //nas/share/jobs/1024/render_script.py
```

```bash
# Linux: applies to this command only
REZ_READ_PACKAGE_CACHE=0 REZ_WRITE_PACKAGE_CACHE=0 \
    rez-env -i /mnt/x/jobs/1024/linux_env.rxt -- hython /mnt/x/jobs/1024/render_script.py
```

Reproduced on Windows with Rez 3.5.0 and a test package; confirm on a farm node under the actual Worker identity.

### 4. Inspect Context Contents
To debug exact resolved versions and environment changes stored in an `.rxt` file:

```bash
rez-context /mnt/x/jobs/1024/linux_env.rxt
```

---

## 4. Troubleshooting Guide

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| `Target application install directory not found` | Host lacks the DCC at the official default path | Inspect `C:\Program Files` or `/opt`, `/usr/autodesk`, `/usr/local` on the host and confirm the exact installed version. |
| `Memcached connection timed out` | Network unreachable or port `11211` blocked by firewall | Test `Test-NetConnection 192.168.0.221 -Port 11211` on Windows or `nc -zv 192.168.0.221 11211` on Linux; Rez fails over cleanly to filesystem resolution. |
| `Target farm host loads wrong-OS binaries (e.g. Linux loads Windows DLL or vice versa)` | A `.rxt` resolved on one OS was handed directly to a farm node on another OS | `.rxt` stores OS-specific variant handles and cannot cross platforms. Always re-resolve `.rxt` on the target platform. |
| `rez-env` aborts with `PermissionError: ... .sys` | Cache directory exists, but the account running `rez-env` lacks write permission (Rez needs to create `.sys/`) | Windows: re-run `setup_client.ps1 -FarmNode -WorkerAccount <Worker identity>` to re-ACL `C:\rez-cache` (on run-as-submitter hosts, run the per-account ACL step in 02 Section 2 with the complete account list instead, and pass `-PerAccountFarm` to any setup rerun). Linux: verify `/var/cache/rez` ownership matches the job execution account; if jobs run under a different account than the systemd unit, replace `CacheDirectory=` with `systemd-tmpfiles` (02 Section 2). Temporary bypass: `--no-pkg-cache` for a new resolve; for an existing `.rxt`, set both `REZ_READ_PACKAGE_CACHE=0` and `REZ_WRITE_PACKAGE_CACHE=0` (see Scenario 3, Step 3). |
| `Local Cache does not copy payloads` | 1. Tested on a workstation (caching is disabled by design: `cache_packages_path = None`)<br>2. `STUDIO_FARM_NODE=1` not present in the Worker process environment<br>3. Package lacks `cachable = True`<br>4. Async copy still in progress | 1. Test caching only on farm nodes; never set `STUDIO_FARM_NODE=1` on workstations.<br>2. Run `rez-config cache_packages_path` inside the Worker environment (expect `C:/rez-cache` or `/var/cache/rez`); if `None`, restart the Deadline Worker service on Windows or run `systemctl daemon-reload` and restart the unit on Linux.<br>3. Verify `cachable = True` in `package.py` (`relocatable = True` ensures relocated payloads work, though it does not trigger caching; Wrappers must not be cached).<br>4. Re-resolve with `rez-env ... --pkg-cache-mode sync` or inspect logs via `rez-pkg-cache --logs`. |
