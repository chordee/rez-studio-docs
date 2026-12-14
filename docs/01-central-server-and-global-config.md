# Rez Central Server & Global Configuration Specification

This document covers central repository layout, base environment binding (`rez-bind`), Memcached resolve cache setup, and the studio-wide production `rezconfig.py` standard.

---

## 1. Base Environment Binding (Bootstrap `rez-bind`)

> [!IMPORTANT]
> **Prerequisites before running this section**
>
> 1. Rez is installed on the host per [00-rez-installation-and-rollout](00-rez-installation-and-rollout.md) (`rez --version` runs cleanly).
> 2. Central `rezconfig.py` (Section 5 below) is in place and `REZ_CONFIG_FILE` points to it.
> 3. The executing account has write permission to `packages/` (see Section 2 ACLs).
>
> See the rollout table in 00 for the complete end-to-end sequence.

A newly created central Rez package repository is completely empty. When subsequent packages declare variants such as `platform-windows` or `platform-linux`, Rez will fail with:
```text
PackageFamilyNotFoundError: package family not found: platform
```

> [!IMPORTANT]
> **`rez-bind` accepts only one package name per invocation**
>
> Passing multiple package names to a single `rez-bind` call raises `unrecognized arguments`.

Before enabling the central repository, run the following commands as a TD account with write access to `packages/`, once on a Windows machine and once on a Linux machine. Under the ACLs in Section 2, farm nodes are read-only on `packages/` and cannot be used to run `rez-bind`:

```bash
# Run on a Windows host (publish individually to the central repo via UNC path; see Section 2)
rez-bind -i //nas/share/rez-system/packages platform
rez-bind -i //nas/share/rez-system/packages arch
rez-bind -i //nas/share/rez-system/packages os

# Run on a Linux TD host with read-write NAS mount (publish individually to the central repo)
rez-bind -i /mnt/x/rez-system/packages platform
rez-bind -i /mnt/x/rez-system/packages arch
rez-bind -i /mnt/x/rez-system/packages os
```

Once bound, the central repository provides native system packages such as `platform-windows`, `platform-linux`, `arch-AMD64`, and `arch-x86_64`.

---

## 2. Central Storage Directory Structure & Permissions

The entire studio shares a single central storage hierarchy with well-defined mount points on Windows and Linux:

* **Windows Mount Point**: `X:\rez-system` (for project browsing; Rez itself on Windows always accesses it via UNC path `\\nas\share\rez-system` for reasons explained in 02 Section 1).
* **Linux Mount Point**: `/mnt/x/rez-system`

> Rez 3.5.0 fixed an issue where mapped drive paths converted to UNC could fail to resolve package repositories, and `resolve_links_on_windows` defaults to `False`. However, this does not change the OS limitation that elevated processes or Windows service accounts may not see a user's mapped network drives, so this architecture continues to use UNC paths. See the [Rez 3.5.0 Release Notes](https://github.com/AcademySoftwareFoundation/rez/releases/tag/3.5.0).

### 1. Directory Layout

```text
X:/rez-system/ (or /mnt/x/rez-system/)
├── config/
│   └── rezconfig.py          # Studio-wide central base configuration
├── installers/
│   └── rez-3.5.0.zip         # Official Rez Release Asset (for offline installation, see 00)
└── packages/                 # Production packages repository
    ├── platform/             # OS platform tags created by rez-bind
    ├── arch/                 # CPU architecture tags created by rez-bind
    ├── os/                   # OS release tags created by rez-bind
    ├── houdini/              # Houdini Wrapper packages
    ├── maya/                 # Maya Wrapper packages
    ├── nuke/                 # Nuke Wrapper packages
    ├── htoa/                 # Arnold for Houdini (Payload package)
    ├── maya_usd/             # Maya-USD (Payload package)
    └── studio_pipeline/      # In-house studio pipeline tools
```

### 2. ACL Permission Matrix

| Role / Host | `config/` Access | `packages/` Access | Purpose |
| :--- | :--- | :--- | :--- |
| **Artist Workstations** | Read-Only | Read-Only | Read config and resolve packages; prevent accidental edits |
| **Render Farm Nodes** | Read-Only | Read-Only | High-concurrency read-only access; avoid race conditions |
| **Pipeline TD / Lead** | Read-Write | Read-Write | Publish production packages via `rez-release` |
| **CI/CD Automation** | Read-Only | Read-Write | Automated release after build and test passes |

### 3. Farm Worker NAS Access Identity

"Render Farm Nodes" in the table above must map to the actual identity that the Deadline Worker uses to authenticate against the NAS. Machine environment variables only tell Rez where to look for files—they grant **zero** filesystem permissions, and `-WorkerAccount` in 02 only sets local directory ACLs.

| Worker Service Logon Identity | Principal to Authorize on NAS |
| :--- | :--- |
| Domain service account (e.g., `STUDIO\svc-deadline`) | That account, or an AD security group containing it |
| gMSA (e.g., `STUDIO\gmsa-deadline$`) | That gMSA, or an AD security group containing it |
| `LocalSystem` | The AD computer accounts of the farm hosts (`STUDIO\RENDER01$`, etc.). `LocalSystem` authenticates over the network as the computer account; place farm hosts into a dedicated AD group (e.g., `STUDIO\rez-farm-nodes`) and grant that group rather than granting `Domain Computers` |
| Local machine account (non-domain) | Cannot authenticate to domain NAS shares; do not use for farm workers |

* **Configure both SMB share permissions and NTFS/filesystem ACLs**: Effective access is the intersection (most restrictive) of the two layers; configuring only one can block access or leave permissions too broad.
* All identities above receive read-only access to `config/` and `packages/`.
* **Linux farm**: NAS access identity is governed by how `/mnt/x` is mounted (NFS UID/GID mapping or CIFS mount credentials). Verify that the account executing the Deadline systemd unit can read `/mnt/x/rez-system`.

---

## 3. Rez Configuration Precedence & Boundaries

> [!WARNING]
> **Central config does not have the highest precedence**
>
> Rez loads configuration layers in the following order (lowest to highest priority):
> 1. Rez built-in `rezconfig.py`
> 2. File pointed to by `REZ_CONFIG_FILE` (this central config)
> 3. User home config `~/.rezconfig` or `~/.rezconfig.py`
> 4. `REZ_*` environment variables (highest priority)
>
> Therefore, render farm nodes must set `REZ_DISABLE_HOME_CONFIG=1` so worker processes cannot be overridden by any local user's personal configuration file.

---

## 4. Memcached Server Integration & Security

This reference environment includes a dedicated Memcached server:
* **Server Address**: `192.168.0.221:11211`

### 1. Caching Scope & Behavior
- **Resolve Caching**: Once a request (such as `houdini==20.5.278 htoa==6.3.3.0`) resolves cleanly, the resolved graph is cached in memory so subsequent identical requests hit immediately with minimal disk traversal.
- **Package Files & Listdir Caching**: Caches repository directory listings and package definition file states, dramatically reducing NAS `stat` / `read` load under heavy farm concurrency.
- **Failover**: Memcached is strictly an acceleration layer. If the server goes offline or times out, Rez automatically falls back to direct filesystem resolution without halting production.

### 2. Network Security
- Memcached provides no built-in authentication and must **never** be exposed to the public internet or untrusted network segments.
- Enforce firewall rules restricting port `11211` exclusively to internal workstation subnets and render farm node IPs.

---

## 5. Production `rezconfig.py`

Placed at `X:/rez-system/config/rezconfig.py` (Linux: `/mnt/x/rez-system/config/rezconfig.py`).

The `rezconfig.py` example below is strictly ASCII-only to avoid locale decoding errors (such as `cp950` on Traditional Chinese Windows). Rez 3.5.0 reads config files without explicitly passing an encoding, `# -*- coding: utf-8 -*-` does not alter how the file reader opens the file, and production CLIs ignore `PYTHONUTF8`. Keep non-ASCII notes in documentation rather than inside this config file.

Note: Helper variables use a leading underscore (e.g., `_rez_root`) to avoid colliding with official Rez config keys; Rez ignores unknown keys:

```python
# -*- coding: utf-8 -*-
"""
Studio Central Rez Configuration
Location: <rez-system>/config/rezconfig.py
ASCII only: production CLI reads this file using the system encoding.
"""
import os
import sys

# ==============================================================================
_default_rez_root = "X:/rez-system" if sys.platform == "win32" else "/mnt/x/rez-system"
_rez_root = os.getenv("STUDIO_REZ_ROOT", _default_rez_root).rstrip("/\\").replace("\\", "/")

# TD development mode adds the local repository before the central one.
packages_path = (
    ["~/rez-client/packages"] if os.getenv("STUDIO_REZ_DEV") == "1" else []
) + [f"{_rez_root}/packages"]

# Local build target and central release target
local_packages_path = "~/rez-client/packages"

release_packages_path = f"{_rez_root}/packages"

# Enable payload caching only on farm nodes.
cache_packages_path = (
    ("C:/rez-cache" if sys.platform == "win32" else "/var/cache/rez")
    if os.getenv("STUDIO_FARM_NODE") == "1" else None
)
package_cache_async = True

# Memcached server: replace with the actual studio address.
memcached_uri = ["192.168.0.221:11211"]

resolve_caching = True

cache_package_files = True
cache_listdir = True

memcached_resolve_min_compress_len = 1024
```

`X:/rez-system` in the code serves as a default for manual testing; formal Windows deployments must set `STUDIO_REZ_ROOT=//nas/share/rez-system` at the Machine level per 02, while Linux uses `/mnt/x/rez-system`. Both `packages_path` and `release_packages_path` derive from this root. `package_cache_async = True` (Rez default, corresponding to `REZ_PACKAGE_CACHE_ASYNC`) copies farm payloads asynchronously in the background; setting it to `False` switches to synchronous copy before command launch (see [02 Section 2](02-client-and-render-farm-deployment.md)).

> [!NOTE]
> **Resolve timeout setting**
>
> There is no `resolve_timeout` key in `rezconfig.py`. To cap resolution duration from the CLI or scripts, pass `rez-env --time-limit <SECONDS>`.

---

## 6. Configuration Verification

Run on any configured workstation or node:

```bash
# Inspect individual config keys (rez-config accepts only one key per call)
rez-config packages_path
rez-config release_packages_path

# List all active configuration file sources
rez-config --source-list

# Check Memcached server status and hit statistics
rez-memcache --stats
```
