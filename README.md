<div align="center">

<img src="src-tauri/icons/128x128.png" width="96" height="96" alt="BeamNG.ModManager Logo" />

# BeamNG.ModManager

**Desktop mod manager, profile switcher, and Official Repository client for BeamNG.drive.**

[![Release](https://img.shields.io/github/v/release/selowx/BeamNG.ModManager?include_prereleases&style=for-the-badge&color=ff6600)](https://github.com/selowx/BeamNG.ModManager/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-1c202a?style=for-the-badge)](https://github.com/selowx/BeamNG.ModManager/releases)
[![Tauri](https://img.shields.io/badge/Tauri-2.2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)](https://tauri.app/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=1c202a)](https://react.dev/)
[![Rust](https://img.shields.io/badge/Rust-2021-DEA584?style=for-the-badge&logo=rust&logoColor=1c202a)](https://www.rust-lang.org/)

[Download](#installation) · [Features](#features) · [Architecture](#architecture) · [Repository Structure](#repository-structure) · [Build from Source](#development--build) · [Changelog](./CHANGELOG.md)

<br />

<img src="docs/assets/preview.png" width="880" alt="BeamNG.ModManager Desktop Preview" />

</div>

---

## Installation

1. Open the [GitHub Releases](https://github.com/selowx/BeamNG.ModManager/releases/latest) page.
2. Download the Windows installer (`BeamNG.ModManager_0.1.1_x64-setup.exe` or `.msi`) under **Assets**.
3. Run the installer and launch **BeamNG.ModManager** — your BeamNG.drive install and user mod paths are detected automatically.

> [!NOTE]
> The desktop application requires **Microsoft Edge WebView2 Runtime** (pre-installed on Windows 10/11). Existing `.zip` archives in `mods/` and `mods_disabled/` are detected without re-downloading.

---

## Features

### Installed Mods Management
- **Active & Disabled Directories:** Manages `mods/` and `mods_disabled/` with `.zip` drag-and-drop installation, bulk enable/disable, and `3 s` filesystem signature polling (`local-mods-changed`).
- **Protection Locks (`pinned`):** Pin essential mods so bulk disables or profile switches never remove them unexpectedly.
- **Per-Mod Update Checking:** Tracks `tag_id` metadata to check individual updates or run **Update All** directly against the Official Repository.

### Profiles v2
- **Switchable Mod Packs:** Organizes mods with `ModProfileRef` metadata, tag filters, and `Strict` / `Keep Protected` pin policies.
- **Safe Switching & Recovery:** Shows a pre-apply diff preview before touching disk, keeps a 1-step **Undo Last Switch** backup, and detects drift when files change outside the app.
- **Live Sync & Sharing:** Synchronizes edits on the active profile straight to disk, batch-downloads missing mods, and supports JSON import/export.

### Download Manager
- **Persistent Queue & Drawer UI:** Two-tier sidebar dock, slide-over transfer drawer, and cross-tab mini status strip with `1–3` concurrent transfer slots.
- **Resumable & Throttled Transfers:** Supports `HTTP Range` (`206`) pause/resume on `.part` files, token-bucket bandwidth throttling, and ZIP magic-header validation.
- **Safe In-Game Staging:** Automatically routes downloads to `mods_staging/` while BeamNG.drive is running.

### Official Repository & In-Game Lua Bridge
- **Resilient Repo Browsing:** Server-side `api.beamng.com` search with HTTP `429`/`503` backoff cooldown reporting and `repo_catalog.json` offline snapshot fallback.
- **In-Game Lua Bridge:** Communicates with `modmanagerBridge.lua` over loopback HTTP/1.1 (`127.0.0.1:23519` + `X-Bridge-Token`) for authenticated browsing, subscriptions, and `/v1/reload` hot-reloading.

### Health Scanner, Settings & Launch Control
- **Parallel Archive Diagnostics:** Inspects installed `.zip` archives in parallel (`rayon`) to detect corrupted archives, duplicate mod IDs, and internal file-overwrite conflicts.
- **Launch & Maintenance Tools:** Persisted `Steam` / `Direct (.exe)` game launch mode, Win32 clipboard input context menu, Explorer folder shortcuts, and scoped cache clearing (`repo`, `local_metadata`, `staging_parts`).

> [!IMPORTANT]
> Clearing caches or editing profiles never deletes user `.zip` archives without an explicit delete action, and `pinned` mods remain preserved across bulk disable operations unless unlocked or overridden by `Strict` policy.

---

## Architecture

```mermaid
flowchart LR
    UI["React 19 + TypeScript + Tailwind v4 UI"] -->|Tauri IPC Commands| Core["Rust Backend (src-tauri)"]
    Core --> Local["local_mods (scanner, ops, profiles, watcher)"]
    Core --> Repo["repo_client (download_manager, throttle, bbcode/parser)"]
    Core --> Bridge["bridge_client (127.0.0.1:23519 + X-Bridge-Token)"]
    Core --> Diag["conflict_scanner (rayon) & cache_manager"]
    Local -->|Sync / Staging| Disk["BeamNG User Folder (mods / mods_disabled / mods_staging)"]
    Bridge -->|HTTP/1.1 Loopback| Lua["In-Game Lua Bridge (modmanagerBridge.lua)"]
```

---

## Repository Structure

```text
BeamNG.ModManager/
├── src/                               # React 19 + TypeScript frontend
│   ├── components/                    # UI views, modals, drawers & primitives (ui/, profiles/)
│   ├── hooks/                         # State orchestration (profiles, downloads, repo, bridge, launcher)
│   ├── constants/                     # View mode configurations
│   ├── data/                          # Structured technical changelog
│   ├── api.ts                         # Typed Tauri invoke wrappers
│   └── i18n.ts                        # UI text dictionary & category labels
├── src-tauri/                         # Tauri v2 / Rust backend
│   ├── assets/bridge/                 # Embedded BeamNG Lua bridge (modmanagerBridge.lua, BridgeSettings.vue)
│   ├── capabilities/                  # Tauri v2 window/shell/dialog capability definitions
│   └── src/
│       ├── bridge_client/             # Loopback bridge client, pacer & XenForo BBCode AST parser
│       ├── local_mods/                # Archive indexer, bulk ops, Profiles v2 & FS watcher
│       ├── repo_client/               # HTML/catalog parser, update checker & resumable download manager
│       ├── cache_manager.rs           # Scoped cache inspection and cleanup
│       ├── conflict_scanner.rs        # Parallel ZIP corruption & conflict analyzer
│       └── lib.rs                     # Tauri builder, managed state & command registration
├── CHANGELOG.md                       # Chronological developer release history
└── package.json
```

---

## Development & Build

### Prerequisites

- **Node.js** (LTS) and `npm`
- **Rust toolchain** (`cargo`, `rustc`); Windows builds require the **MSVC** toolchain, not MinGW/GNU/LLVM
- **Windows:** Microsoft Edge WebView2 Runtime & Visual Studio C++ Build Tools (required by Tauri v2)

### Commands

```bash
# Install frontend dependencies
npm ci

# Run in development mode (Vite dev server + Tauri window)
npm run tauri dev

# Type-check and bundle frontend assets (dist/)
npm run build

# Run Rust compile checks and unit tests
cargo check --manifest-path src-tauri/Cargo.toml
cargo test --manifest-path src-tauri/Cargo.toml

# Build Windows release executables & NSIS/MSI installers
rustup toolchain install stable-x86_64-pc-windows-msvc --profile minimal
rustup target add x86_64-pc-windows-msvc
npm run build:windows
```

Windows release builds explicitly target `x86_64-pc-windows-msvc` and statically
link the VC runtime via `.cargo/config.toml`. Non-MSVC Windows targets are
rejected by the build script to prevent missing MinGW runtime DLLs such as
`libunwind.dll` ([#1](https://github.com/selowx/BeamNG.ModManager/issues/1)).
Run commands from the repository root so Cargo loads this configuration.

The Windows CI workflow builds both installers, checks the executable's DLL
imports, and starts it with a system-only `PATH` before uploading the installers
as the `windows-installers` artifact. For the same check locally, run this from
a Visual Studio developer PowerShell after building:

```powershell
./scripts/check-windows-runtime.ps1 -ExePath src-tauri/target/x86_64-pc-windows-msvc/release/beamng-mod-manager.exe
```
