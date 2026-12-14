# Rez Studio Rollout Architecture & Simulation Planning Overview

This documentation serves as the top-level blueprint for rolling out the Rez package management and environment resolution system in a mixed-OS studio environment (Windows/Linux artist workstations + Windows/Linux hybrid render farm).

The deployment baseline is **Rez 3.5.0**. See [07 Verification Record](docs/07-environment-resolution-and-farm-verification.md) for Windows/Python 3.11 verification results and uncovered scope, and [00 Installation Guide](docs/00-rez-installation-and-rollout.md) for upgrade and offline installation prerequisites.

This planning series defines deployment and verification steps for the following environment:
1. **Central Storage & Mounts**: Windows `X:\rez-system` and Linux `/mnt/x/rez-system`.
2. **High-Performance Resolve Caching**: Dedicated Memcached server at `192.168.0.221:11211`.
3. **Dual-Track Client Separation**: Separating "Track A (Rez Execution Core)" from "Track B (Personal Local Test Package Repository)".
4. **Default-Install DCC Wrappers**: Full wrapper specifications for **Houdini**, **Maya**, and **Nuke** installed at standard local/farm default paths.
5. **Seamless Farm Restoration**: Platform-specific Context files (`.rxt`) combined with local caching (`cache_packages_path`) to greatly reduce concurrent farm read bandwidth against the NAS.

---

## 1. System Topology & Architecture Diagram

![Rez Studio Topology and Data Flow Diagram](assets/rez-topology.svg)

---

## 2. Core Architectural Decisions

### 1. Dual-Track Directory Separation: Track A & Track B
- **Track A (Rez Execution Core - `rez-client/venv`)**:
  Every workstation and render farm node has a standalone local Rez Python virtual environment providing native CLI tools (`rez`, `rez-env`, `rez-build`, `rez-context`, etc.). This prevents network storage jitter from halting local CLI commands.
- **Track B (Personal Local Test Repository - `rez-client/packages`)**:
  Reserved for Pipeline TDs and developers to build and test new packages locally (`rez-build -i`). The central `rezconfig.py` prepends this directory to `packages_path` only for accounts with `STUDIO_REZ_DEV=1` explicitly set; regular artist and farm accounts neither create nor search local dev repositories.

### 2. Memcached Server for Resolve Acceleration
For large productions or complex plugin dependency graphs, Rez resolution performs heavy filesystem `stat` and read operations. Pointing to `192.168.0.221:11211` caches resolve results and package definitions in memory, significantly speeding up workstation launches and preventing NAS saturation during burst farm startups.

### 3. Commercial DCCs Use Wrapper Mode
Storing entire Houdini, Maya, and Nuke installations on a central NAS consumes hundreds of gigabytes and causes massive network throughput spikes when artists or farm nodes launch concurrently. This architecture strictly follows the principle of **"installing commercial DCCs at default local paths and storing only lightweight Wrapper Packages in Rez"**, where `package.py` detects the OS and path dynamically to inject environment variables.

### 4. Renderer Plugins & Extensions Use Payload Mode (Variants)
Unlike locally installed DCCs, plugins such as **Arnold (HtoA)** and **Maya-USD** are deployed as physical payloads directly to the central NAS. By declaring `variants` (e.g., `["platform-windows", "houdini==20.5.278"]`), Rez automatically loads the exact binary components and Python modules compatible with the OS and host DCC version.

---

## 3. Documentation Series Index

The planning notes are organized in rollout order as follows:

0. [00-rez-installation-and-rollout](docs/00-rez-installation-and-rollout.md): Official Rez installation source and version pinning, `install.py` vs `pip` vs `-p`, end-to-end rollout order, and the Linux deployment script.
1. [01-central-server-and-global-config](docs/01-central-server-and-global-config.md): Central storage layout, base environment binding (`rez-bind`), Memcached setup, and production `rezconfig.py`.
2. [02-client-and-render-farm-deployment](docs/02-client-and-render-farm-deployment.md): Windows/Linux workstation Track A/B setup, environment variables, and cross-platform farm `.rxt` dispatch workflow.
3. [03-dcc-wrapper-spec-and-default-paths](docs/03-dcc-wrapper-spec-and-default-paths.md): Commercial DCC Wrapper mechanism, default path matrix, and seven authoring rules.
4. [04-houdini-wrapper-package](docs/04-houdini-wrapper-package.md): Cross-platform Houdini Wrapper `package.py` and environment configuration.
5. [05-maya-wrapper-package](docs/05-maya-wrapper-package.md): Cross-platform Maya Wrapper `package.py`, launch config, and farm preference isolation.
6. [06-nuke-wrapper-package](docs/06-nuke-wrapper-package.md): Cross-platform Nuke Wrapper `package.py`, physical shims, and farm isolation.
7. [07-environment-resolution-and-farm-verification](docs/07-environment-resolution-and-farm-verification.md): End-to-end simulation walkthrough, Memcached hit checks, and cross-platform Context verification.
8. [08-payload-package-spec-and-variants](docs/08-payload-package-spec-and-variants.md): Payload package principles, binary ABI dependency matrix, and `{root}` dynamic resolution.
9. [09-htoa-arnold-houdini-plugin](docs/09-htoa-arnold-houdini-plugin.md): Arnold for Houdini (HtoA) Payload package, `HOUDINI_PATH` stacking, and Kick CLI.
10. [10-maya-usd-plugin-package](docs/10-maya-usd-plugin-package.md): Modular Maya-USD Payload package, Autodesk Module (`.mod`) integration, and USD API verification.
