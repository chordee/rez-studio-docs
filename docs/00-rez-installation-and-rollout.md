# Rez Installation & Rollout Sequence

This document specifies the official installation source, installation methods, and end-to-end rollout order from scratch. Documents 01 through 10 assume the steps in this guide have been completed.

---

## 1. Installation Source: Official Upstream Repository

* **Source**: Official [`AcademySoftwareFoundation/rez`](https://github.com/AcademySoftwareFoundation/rez), pinned to tag **`3.5.0`** (official classifiers list Python 3.8 through 3.13; verified locally on Python 3.11).
* **Forking not recommended**: Studio customizations can be handled through the central `rezconfig.py` and package definitions without modifying Rez source code. Only fork when a Rez core patch is required and has not yet been merged upstream, and distinguish forks with a custom tag (e.g., `3.5.0-studio.1`).
* **Offline Installer Package**: Download one copy of the fixed Release Asset onto the central NAS. Both deployment scripts prefer the NAS copy so render farm nodes do not require GitHub internet access:
  ```text
  Source: https://github.com/AcademySoftwareFoundation/rez/releases/download/3.5.0/3.5.0.zip
  Target: X:/rez-system/installers/rez-3.5.0.zip (Linux: /mnt/x/rez-system/installers/rez-3.5.0.zip)
  ```
* **Pinned Installer Hash**:
  GitHub auto-generated tag source archives (`archive/refs/tags/...`) can change byte-for-byte when backend compression changes (see [GitHub source code archive stability](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)).
  Therefore, this architecture uses the fixed Release Attached Asset (`releases/download/3.5.0/3.5.0.zip`) to avoid auto-generated archive compression changes. The SHA-256 digest is published via the [GitHub Release API](https://api.github.com/repos/AcademySoftwareFoundation/rez/releases/tags/3.5.0) and pinned in both deployment scripts:
  - **Official Published SHA-256**: `bdba63820d1e1280a0adb6f65d71ae4c6d4ac6b3680d85eb81c914587a0112a8`
  Both deployment scripts embed this fixed digest and verify it strictly before extraction. After placing the file on the NAS, you can also verify it manually:
  ```bash
  sha256sum /mnt/x/rez-system/installers/rez-3.5.0.zip                              # Linux
  Get-FileHash -Algorithm SHA256 X:\rez-system\installers\rez-3.5.0.zip           # Windows PowerShell
  ```
  Keep the expected hash inside version-controlled deployment scripts rather than storing a checksum file alongside the zip on the NAS—otherwise an attacker replacing the zip could replace the checksum file as well. If the upstream asset is ever replaced, hash verification fails closed and aborts installation.
* **Offline Deployment Prerequisite**: The zip on the NAS only provides Rez source code. `install.py` still runs `pip install .`, which may need build dependencies such as `setuptools` when building in an isolated environment. For fully air-gapped deployments, prepare a tested wheelhouse for the target Python/platform and set `PIP_NO_INDEX=1` and `PIP_FIND_LINKS` pointing to that directory before running the deployment script; copying only the Rez zip is not sufficient for offline installation.
* **Pre-Upgrade Validation**: Keep backups of the old installation and Machine/service environment variables. On Windows, use the hash-verified source and run `install.py C:\rez-client-3.5.0\venv` directly with a verified full-path Python executable (do **not** run `setup_client.ps1` yet). On Linux, run the script in Section 4 with `INSTALL_DIR=/opt/rez-client/3.5.0`. Using the full path to the new CLI, verify config loading, package resolution, existing `.rxt` contexts, and DCC launches. **Never move or rename an existing venv**—its launchers embed absolute paths baked at install time.
* **Cutting Over**: After Windows validation succeeds, run `setup_client.ps1 -ClientDir C:\rez-client-3.5.0` from [02](02-client-and-render-farm-deployment.md) with your original `-RezRoot` and farm flags; it detects the matching installed version, skips re-installation, updates Machine environment variables, and moves the new CLI path to the front of `Path`. On Linux, update `/etc/profile.d/rez.sh`, `/etc/environment.d/rez.conf` (Linux desktop workstations), and systemd overrides (farm services) depending on machine role. Have Windows users sign out and back in, relogin on Linux workstations, and restart farm services, then re-verify under the actual runtime accounts. On Windows farm hosts that run jobs as individual submitters, pass `-PerAccountFarm` on every run of the current script so the per-account ACLs from [02 Section 2](02-client-and-render-farm-deployment.md) are never reset.
* **Rollback**: Switch back to the backed-up CLI paths and environment configuration. If rolling back via the Windows deployment script, you must use the script pinned to that older Rez version and hash **that also includes the updated `Path` prepend/dedup logic from 02**, passing the old `-ClientDir` and original parameters (the 3.5.0 script refuses a 3.4.0 install, and older unpatched scripts do not move an already-present path back to index 0). On Windows farm hosts that run jobs as individual submitters, the older script must also support `-PerAccountFarm`: scripts without it ignore the unknown switch and, when `-WorkerAccount` is also passed, recursively reset every per-account ACL. If it lacks that support, do not run it; restore the backed-up Machine `Path` and environment variables directly. Sign out/in or restart services afterward and verify `rez --version` and config loading.

---

## 2. Comparison of Three Installation Methods

| Method | Output | Use Case |
| :--- | :--- | :--- |
| **`install.py <DEST>`** (Adopted here) | Isolated production install; CLIs at `<DEST>/bin/rez/` (Windows: `<DEST>\Scripts\rez\`) | Production workstations, render farms, and TD machines |
| `pip install rez` | Standard Python package; prints `Pip-based rez installation detected` at runtime | Quick evaluation only |
| `install.py -p <REPO>` | Installs Rez itself as a Rez package (API only, no CLI tools) | In-house tools needing `import rez` inside a Rez-resolved environment |

> [!IMPORTANT]
> **Why production deployments must use `install.py`**
>
> `install.py` builds CLI launchers using an isolated interpreter and `sys.path` (with `-E`). After entering a `rez-env` shell, even if a plugin (such as HtoA) modifies `PYTHONPATH`, subsequent `rez` commands executed in that same shell are not polluted. A plain `pip` install lacks this runtime isolation.

> [!NOTE]
> **Prerequisites for `install.py -p`**
>
> Packages created with `-p` declare variants of the form `[platform-*, arch-*, os-*, python-*]` (for example `platform-linux`, `arch-x86_64`, `os-Ubuntu-24.04`, `python-3.11`). The target repository must already have `platform`, `arch`, `os`, and `python` (`rez-bind python`) bound, otherwise resolution will fail. Standard deployments do not need `-p`.

---

## 3. Rollout Order (From Scratch)

| Step | Task | Owner / Host | Reference |
| :--- | :--- | :--- | :--- |
| 1 | Create `config/`, `packages/`, and `installers/` on the NAS and configure ACLs | IT | [01 Section 2](01-central-server-and-global-config.md) |
| 2 | Place central `rezconfig.py` | Pipeline TD | [01 Section 5](01-central-server-and-global-config.md) |
| 3 | Place `rez-3.5.0.zip` in `installers/` and verify its SHA-256 matches both deployment scripts | Pipeline TD | Section 1 above |
| 4 | Install Rez on TD admin machine (shared local install, requires admin/root) | Pipeline TD | Windows: [02 Section 1](02-client-and-render-farm-deployment.md); Linux: Section 4 below |
| 5 | Verify Rez CLI and central config loading | Pipeline TD | Section 5 below |
| 6 | Run `rez-bind` for `platform`, `arch`, and `os` once on Windows and once on Linux | Pipeline TD | [01 Section 1](01-central-server-and-global-config.md) |
| 7 | Deploy DCC Wrapper packages and Payload plugin packages | Pipeline TD | Docs 03 to 10 |
| 8 | Deploy artist workstations and render farm nodes (run once per host as admin/root; shared by all users) | IT / Pipeline TD | [02](02-client-and-render-farm-deployment.md) |

> [!WARNING]
> **`rez-bind` must run on each target platform under an account with write permissions**
>
> `rez-bind platform` binds the platform of the **machine currently executing it**, so `platform-windows` must be bound on Windows and `platform-linux` on Linux. Under the ACL layout in 01, farm nodes have read-only access to `packages/`, so Linux binding must be run from a Linux TD machine with read-write NAS access—never from a read-only farm worker account.

---

## 4. Linux Installation (Workstations, TD Machines & Farm Nodes)

For Windows workstations and Windows farm nodes, use `setup_client.ps1` in [02](02-client-and-render-farm-deployment.md). On Linux hosts, run the script below as `root` or an account with write permissions to the target installation directory:

```bash
#!/usr/bin/env bash
# setup_rez_linux.sh - Linux workstation / TD host / farm node Rez deployment script (requires root or install-dir write access)
set -euo pipefail
# Ensure /opt/rez-client and installed files are readable/executable by regular Linux artist and worker accounts
# (prevents stricter default root umasks such as 0027 from breaking shared access)
umask 022

REZ_VERSION="3.5.0"
# SHA-256 of official Release Asset 3.5.0.zip (see Section 1)
REZ_ARCHIVE_SHA256="${REZ_ARCHIVE_SHA256:-bdba63820d1e1280a0adb6f65d71ae4c6d4ac6b3680d85eb81c914587a0112a8}"
REZ_ROOT="${REZ_ROOT:-/mnt/x/rez-system}"
INSTALL_DIR="${INSTALL_DIR:-/opt/rez-client/venv}"
PYTHON="${PYTHON:-/usr/bin/python3}"

if [[ ! "$REZ_ARCHIVE_SHA256" =~ ^[0-9a-fA-F]{64}$ ]]; then
    echo "Error: REZ_ARCHIVE_SHA256 is not set; please provide the SHA-256 of rez-$REZ_VERSION.zip" >&2
    exit 1
fi

# 1. Check Python version (this rollout uses Python 3.8-3.13) and venv/ensurepip modules
"$PYTHON" -c 'import sys, venv, ensurepip; v = sys.version_info[:2]; sys.exit(0 if (3, 8) <= v < (3, 14) else f"Python {v[0]}.{v[1]} is outside supported range 3.8-3.13")'

# Never overwrite an existing environment; specify a new INSTALL_DIR when upgrading
if [[ -e "$INSTALL_DIR" ]]; then
    echo "Error: $INSTALL_DIR already exists; specify a new INSTALL_DIR, validate it, then switch PATH" >&2
    exit 1
fi

# 2. Prefer installer package from NAS; fall back to GitHub download if missing
tmp_dir="$(mktemp -d)"
trap 'rm -rf "$tmp_dir"' EXIT
archive="$tmp_dir/rez-$REZ_VERSION.zip"
nas_archive="$REZ_ROOT/installers/rez-$REZ_VERSION.zip"
if [[ -f "$nas_archive" ]]; then
    cp "$nas_archive" "$archive"
else
    echo ">>> $nas_archive not found on NAS; downloading official Release Asset from GitHub" >&2
    curl -fsSL -o "$archive" "https://github.com/AcademySoftwareFoundation/rez/releases/download/$REZ_VERSION/$REZ_VERSION.zip"
fi

# Verify SHA-256 before extraction to guard against NAS corruption or tampering
echo "${REZ_ARCHIVE_SHA256,,}  $archive" | sha256sum -c --quiet - || {
    echo "Error: Installer SHA-256 mismatch; aborting installation" >&2
    exit 1
}

# 3. Extract and create production install via official install.py (target dir must not already exist)
"$PYTHON" -m zipfile -e "$archive" "$tmp_dir"
"$PYTHON" "$tmp_dir/rez-$REZ_VERSION/install.py" -v "$INSTALL_DIR"

# 4. Smoke Test: compare installed Rez version against pinned version
installed_ver="$("$INSTALL_DIR/bin/rez/rez" --version | grep -oE 'Rez [0-9]+\.[0-9]+\.[0-9]+' | cut -d' ' -f2 || true)"
if [[ "$installed_ver" != "$REZ_VERSION" ]]; then
    echo "Error: Installed Rez version is ${installed_ver:-unknown}, expected $REZ_VERSION" >&2
    exit 1
fi
echo ">>> Verification succeeded! Current Rez version: $installed_ver"
```

Usage:

```bash
sudo ./setup_rez_linux.sh
# Override NAS root, install location, or Python interpreter:
sudo REZ_ROOT=/mnt/x/rez-system INSTALL_DIR=/opt/rez-client/venv PYTHON=/usr/bin/python3.11 ./setup_rez_linux.sh
# Or pass the hash via environment variable without editing the script (keep quotes around the hash):
sudo env REZ_ARCHIVE_SHA256='<paste-recorded-SHA-256>' ./setup_rez_linux.sh
```

> [!NOTE]
> On Debian/Ubuntu systems, system Python often omits `venv` by default and step 1 will fail. Install the matching `python3-venv` package before running the script.

### Environment Variable Configuration

* **Interactive login shells** (Linux workstation terminals, SSH sessions, TD operations): write to `/etc/profile.d/rez.sh` (workstations and TD hosts must **not** set `STUDIO_FARM_NODE`):
  ```bash
  export PATH="/opt/rez-client/venv/bin/rez:$PATH"
  export REZ_CONFIG_FILE="/mnt/x/rez-system/config/rezconfig.py"
  export STUDIO_REZ_ROOT="/mnt/x/rez-system"
  ```
* **Linux graphical desktop workstations** (GNOME/KDE launching DCCs from GUI launchers without passing through a login shell may skip `/etc/profile.d/`): write to `/etc/environment.d/rez.conf` (takes effect on next desktop login and coexists cleanly with `/etc/profile.d/rez.sh`):
  ```ini
  PATH=/opt/rez-client/venv/bin/rez:${PATH}
  REZ_CONFIG_FILE=/mnt/x/rez-system/config/rezconfig.py
  STUDIO_REZ_ROOT=/mnt/x/rez-system
  ```
* **Systemd services such as Deadline (render farm nodes)**: systemd system units do not read `/etc/profile.d/` or `/etc/environment.d/`; configure them in unit drop-in overrides including `PATH`, `STUDIO_FARM_NODE=1`, and `REZ_DISABLE_HOME_CONFIG=1` as detailed in [02 Section 2](02-client-and-render-farm-deployment.md).

---

## 5. Post-Install Verification

```bash
# 1. Verify Rez version and executable location
rez --version

# 2. Verify central config is loaded (should list both Rez built-in rezconfig.py and central rezconfig.py)
rez-config --source-list

# 3. Verify package search path points to central repository
rez-config packages_path
```

If `rez-config --source-list` shows only Rez's built-in `rezconfig.py`, `REZ_CONFIG_FILE` is not active in the current session—check your environment variable setup and open a new shell or restart the service.
