# Bloody Hell Docs (`bloody-hell-velvet-lab`)

Personal cross-platform (**Windows native + WSL2 Ubuntu 22.04**) CLI, TUI, and native GPU desktop GUI documentation browser and learning companion for the [Blood](https://blood-lang.org/) programming language.

Combines upstream docs from `anomalyco/blood` (synced on demand via Git sparse-checkout) with local Blood toolchain docs (`blood guide`, `blood map`), styled after [https://blood-lang.org/](https://blood-lang.org/) (*Ink-Stamped Terminal Noir* — `#0a0a0a` ground, `#dc1f3a` crimson accents, sharp `0px` editorial geometry, `260px` / `28 cols` 2-pane reader).

Pinned toolchain: **`0.0.25`** in [workspace.blood](./workspace.blood) (18 verified first-party dependencies locked in [package.lock](./package.lock)).

---

## Workspace Layout

| Path | Package | Role |
| :--- | :--- | :--- |
| `pkg/core` | `vp.core` | Shared domain schemas, typed-effect services (`Git`, `BloodCli`, `Sandbox`), sparse-checkout sync, `pkg/fuzzy` doc + symbol search, `pkg/md` rendering, atomic JSON persistence, and smart `TempDir` snippet runner |
| `pkg/theme` | `vp.theme` | Pure-`std` `blood-lang.org` palette (20 roles), `.tk-*` syntax tokens (11 tokens), layout metrics, and TrueColor/ANSI-256/`NoColor` helpers (`caps: []`) |
| `apps/cli` | `vp.cli` | Scriptable CLI (`sync`, `list`, `read`, `search`, `diff`, `run`, `bookmark`, `progress`, `note`, `theme`) |
| `apps/tui` | `vp.tui` | Interactive Editorial 2-Pane terminal reader (`pkg/tui` over zero-C `pkg/terminal`) |
| `apps/gui` | `vp.gui` | Native desktop GPU reader (`pkg/ui` + `ui.app`: Direct3D 12 / DirectWrite + PE `VERSIONINFO` on Windows; Vulkan / WSLg on Linux) |

### Documentation & Audit Snapshots

| Document | Scope |
| :--- | :--- |
| [docs/design/architecture.md](./docs/design/architecture.md) | 5-package DAG, typed-effect services, capability/grant matrix, domain schemas, Windows/WSL2 guardrails |
| [docs/design/workflows.md](./docs/design/workflows.md) | Offline-first startup, hybrid sync & diff, indexing & fuzzy search, learning state, smart sandbox runner |
| [docs/design/ui-theme.md](./docs/design/ui-theme.md) | Exact `blood-lang.org` color/syntax tokens, typography, Editorial 2-Pane wireframes, keybindings |
| [docs/design/testing.md](./docs/design/testing.md) | 4-layer Blood testing pyramid (`MemFs`/fakes, `pkg/verify`, headless TUI/GUI + zero-alloc, tagged E2E) |
| [docs/snapshots/AUDIT_SUMMARY.md](./docs/snapshots/AUDIT_SUMMARY.md) | Tracked text/ANSI verification snapshots for CLI, TUI, and GUI (Windows D3D12 + WSL2) |
| [ROADMAP.md](./ROADMAP.md) | Locked design decisions and completed Milestone 0–Phase 4 summary |

---

## Local Cache Locations (Outside Git)

Upstream mirror files, symbol cache, and personal learning state are never stored inside this repository:

- **Windows:** `%LOCALAPPDATA%\bloody-hell-docs\` (`mirror\`, `state.json`, `symbols.json`)
- **WSL2 / Linux:** `$XDG_CACHE_HOME/bloody-hell-docs/` or `~/.cache/bloody-hell-docs/` (`mirror/`, `state.json`, `symbols.json`)

If `state.json` is corrupted on disk, `vp.core` preserves it as `state.json.bak` before initializing a clean default state.

---

## Prerequisites & Cross-Platform Requirements

### Windows 10/11 Native (`x86_64-v3`)

| Requirement | Version / Location | Notes |
| :--- | :--- | :--- |
| **Blood toolchain** | `0.0.25` (`%LOCALAPPDATA%\Programs\Blood\bin`) | Pinned by `workspace.blood` |
| **LLVM / Clang + `lld-link`** | Clang 16+ (`C:\Program Files\LLVM\bin`) | Required for native builds & `ui` C sources |
| **MSVC C++ Build Tools** | Visual Studio Build Tools | Provides Windows linker/CRT libraries |
| **Windows 11 SDK** | **`10.0.22621+`** (`10.0.26100+` / `10.0.28000+` verified) | **Required for `vp.gui` native D3D12 linking.** Blood `v0.0.25`'s `pkg/ui/win/d3d12_win.c` uses the 2-arg C vtable signature for `GetCPUDescriptorHandleForHeapStart`; older `10.0.19041.0` fails C compilation. |
| **Git** | Git for Windows | Required for `sync` sparse-checkout |
| **Windows Terminal** *(recommended)* | Any TrueColor terminal | For full 24-bit `blood-lang.org` CLI/TUI colors |

Install Windows 11 SDK (if missing):

```powershell
winget install --id Microsoft.WindowsSDK.10.0.28000 --exact --source winget
```

*(If upgrading from Windows 10 SDK `10.0.19041.0`, clear stale depfiles once with `blood cache prune --max-gb 0; blood pkg fetch`.)*

If your current PowerShell session opened before installing Blood/LLVM:

```powershell
$env:Path = "$env:LOCALAPPDATA\Programs\Blood\bin;C:\Program Files\LLVM\bin;" + $env:Path
blood --version
```

### WSL2 Ubuntu 22.04 (`x86_64`)

| Requirement | Version / Package | Notes |
| :--- | :--- | :--- |
| **Blood toolchain** | `0.0.25` (`~/.blood/bin`) | Run `blood pkg fetch` once inside WSL2 |
| **Clang + LLD** | Clang 16+ (`clang-18` + `lld-18`) | Native Linux builds + `--dev --symbols` DWARF |
| **Git** | `git` | Required for `sync` sparse-checkout |
| **Vulkan Runtime** | `libvulkan1` (Mesa / `libvulkan.so.1`) | Required for `vp.gui` linking and rendering |
| **WSLg** *(optional)* | Built into Windows 11 WSL2 | Needed only to open live GUI windows from WSL2 |

When invoking WSL2 from Windows PowerShell, pass a clean Linux `PATH` (avoiding spaces from Windows `PATH` entries):

```sh
export PATH="$HOME/.blood/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
blood --version
```

---

## Verification, Tests & Native Builds

```sh
# 1. Static check & lint (all 5 packages)
blood check
blood lint

# 2. Unit, formal (pkg/verify), & headless UI/zero-alloc tests
blood test --skip-tag e2e --skip-tag snapshot

# 3. Offline E2E tests (local bare-Git fixture + live blood CLI/Sandbox/GUI/TUI)
blood test --tag e2e

# 4. Regenerate tracked text/ANSI TUI snapshots under docs/snapshots/tui/
blood test --tag snapshot

# 5. Native builds (Windows .exe embeds PE VERSIONINFO for vp.gui)
blood build vp.cli.main -o vp-cli
blood build vp.tui.main -o vp-tui
blood build vp.gui.main -o vp-gui
```

*(On WSL2 Ubuntu 22.04, add `--dev --symbols` to emit ELF binaries with DWARF `debug_info` for CodeLLDB.)*

---

## Launching Applications & CLI Commands

### Desktop GUI & Interactive TUI

```sh
# Native Desktop GUI (Direct3D 12 on Windows, Vulkan/WSLg on WSL2)
blood run vp.gui.main
blood run vp.gui.main -- --help
blood run vp.gui.main -- --cache-dir <path>

# Interactive Editorial 2-Pane TUI
blood run vp.tui.main
blood run vp.tui.main -- --help
blood run vp.tui.main -- --cache-dir <path>
```

### CLI Reference

```sh
blood run vp.cli.main
blood run vp.cli.main -- sync [--release|--latest]
blood run vp.cli.main -- list [--source guide|repo|map] [--bookmarked] [--unread] [--noted]
blood run vp.cli.main -- read <doc_id> [--raw]
blood run vp.cli.main -- search <query> [--limit N] [--reindex]
blood run vp.cli.main -- diff
blood run vp.cli.main -- run <doc_id|path> [--block N] [--preview] [--timeout-ms N]
blood run vp.cli.main -- bookmark <doc_id>
blood run vp.cli.main -- progress [done <doc_id>]
blood run vp.cli.main -- note list
blood run vp.cli.main -- note <doc_id> [set <text> | delete]
blood run vp.cli.main -- theme
```

Global CLI flags: `--no-color`, `--ansi256`, `--truecolor`, `--cache-dir <path>`.
Short `--source` aliases `g`, `r`, and `m` are accepted alongside `guide`, `repo`, and `map`. Use `--` in `search` to pass literal flag-like queries (e.g. `search -- --limit`). Invalid flags or extra arguments exit with code `2`.

---

## Keybindings Reference

### TUI (`vp.tui`)

| Key | Action |
| :--- | :--- |
| `j` / `k`, `Down` / `Up` | Move rail selection / scroll reader or diff modal |
| `PgUp` / `PgDn`, `g` / `G` (`Home`/`End`) | Page scroll / jump to top or bottom |
| `Enter` | Open selected document / jump to search or symbol line |
| `/` or `Ctrl+K` | Open Fuzzy Search modal (docs + `std`/`pkg` symbols) |
| `1`..`6` | Switch source tab (`1` All, `2` Guide, `3` Repo, `4` Map, `5` Bookmarks, `6` Notes) |
| `b` | Toggle Left Rail (auto-collapses below `88` cols) |
| `m` / `d` | Toggle bookmark / mark document completed |
| `n` | Toggle Bottom Drawer on multiline Notes (`Enter` newline, `Ctrl+S` save, `Ctrl+D` delete) |
| `r` / `[` / `]` / `p` / `o` | Run snippet / previous block / next block / toggle Preview / toggle Runner drawer |
| `C` / `S` / `W` / `?` | Toggle channel (`release-tag`/`latest-head`) / Sync mirror / What's New diff / Help |
| `Tab` | Cycle focus (`Rail` -> `Reader` -> `Drawer`) |
| `Esc` / `q` / `Ctrl+C` | Close modal or drawer / quit cleanly (`Ctrl+C` quits from anywhere) |

Header badges (`release-tag`/`latest-head`, `S sync`, `W diff`, `? help`) and drawer tabs are also clickable.

### Desktop GUI (`vp.gui`)

| Key / Control | Action |
| :--- | :--- |
| `j` / `k`, `Down` / `Up` | Move selection in Left Rail / Search modal |
| `Enter` | Open selected document / search hit |
| `/` or `Ctrl+K` (or `Search /`) | Open Fuzzy Search modal (docs + `SYM` symbols) |
| `1`..`6` (or tab strip) | Switch source tab (`6` = Notes) |
| `b` (or `Rail b`) | Toggle Left Rail (auto-collapses below `860pt`, separate wide/narrow state) |
| `m` / `d` (or header pills) | Toggle bookmark / mark completed |
| `n` (or `Notes (n)`) | Toggle Bottom Drawer on Notes (`Ctrl+S` save, `DELETE` button) |
| `r` / `[` / `]` / `p` / `o` | Run snippet / prev block / next block / toggle Preview / toggle Runner drawer |
| `Shift+C` (or channel pill) | Toggle channel (`release-tag` / `latest-head`) and refresh drift status |
| `Shift+S` (or `Sync S`) | Trigger explicit sparse-checkout sync and open What's New diff |
| `Shift+W` (or `Diff W`) | Toggle What's New diff modal (`Diff <-> Help` switches cleanly) |
| `?` (or `? Help`) | Toggle Help modal |
| `Esc` / scrim click / `Close (Esc)` | Close active modal or bottom drawer (clicks inside modals stay isolated) |
| `q` / `Ctrl+Q` | Quit cleanly (`q` when no modal/notes field is active) |

---

## WSL2 CodeLLDB Debugging

Blood's `--symbols` flag emits DWARF line info on Linux x86-64 (not native Windows yet). Preconfigured `.vscode/tasks.json` and `.vscode/launch.json` targets are included:

1. Open this repository in **VS Code / Antigravity via Remote - WSL** (`Ubuntu-22.04`).
2. Install the **CodeLLDB** extension (`vadimcn.vscode-lldb`).
3. Press **F5** and choose `Debug vp.cli (WSL2)` or `Debug vp.tui (WSL2)` (binaries compile to gitignored `build/debug/` with `--dev --symbols`).

---

## Troubleshooting

- **`blood : The term 'blood' is not recognized` on Windows:** Prepend `$env:LOCALAPPDATA\Programs\Blood\bin;C:\Program Files\LLVM\bin` to `PATH` or open a fresh terminal after installing Blood/LLVM.
- **`d3d12_win.c: too many arguments` on Windows (`vp.gui`):** You are compiling against Windows 10 SDK `10.0.19041.0`. Install Windows 11 SDK (`winget install --id Microsoft.WindowsSDK.10.0.28000 --exact --source winget`).
- **`I/O errno 11 (Resource temporarily unavailable): verify ... d3d12_win.c` after upgrading Windows SDK:** Clear stale pre-SDK object depfiles via `blood cache prune --max-gb 0 && blood pkg fetch`, then re-run `blood test`.
- **`missing package provenance receipt` on WSL2:** Run `blood pkg fetch` inside WSL2 with `~/.blood/bin` on `PATH`.
- **No colors in CLI output (`TERM=dumb`):** Pass `--truecolor` or `--ansi256` (or run inside Windows Terminal).

---

## Unofficial Project & Licensing Notice

- Bloody Hell Docs (`bloody-hell-velvet-lab`) is an independent, unofficial personal/community project and is **not affiliated with, endorsed by, or sponsored by Anomaly** or the official Blood programming language project.
- Upstream [Blood](https://github.com/anomalyco/blood) is licensed under the **MIT License** (`Copyright (c) 2026 Anomaly`). Bloody Hell Docs fetches upstream documentation into your local user cache at runtime and does **not** redistribute upstream Blood source code or docs in this repository.
- The dark editorial palette in `vp.theme` is inspired by [blood-lang.org](https://blood-lang.org/) using native OS fonts and original Blood source code. Compiled release binaries will bundle the required upstream third-party attribution notices (`THIRD-PARTY-NOTICES.md`, planned for Phase 4.5).
